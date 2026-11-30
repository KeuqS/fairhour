name: AI implements issues

on:
  issues:
    types: [opened]
  workflow_dispatch:
  schedule:
    - cron: '0 3 * * *'

permissions:
  contents: write
  issues: write
  pull-requests: write

concurrency:
  group: ai-issues
  cancel-in-progress: false

jobs:
  list:
    runs-on: ubuntu-latest
    # Security: only issues opened by you or by your backlog workflow
    if: >-
      github.event_name != 'issues' ||
      github.event.issue.user.login == github.repository_owner ||
      github.event.issue.user.login == 'github-actions[bot]'
    outputs:
      issues: ${{ steps.list.outputs.issues }}
    steps:
      - id: list
        env:
          GH_TOKEN: ${{ secrets.GH_PAT }}
        run: |
          if [ "${{ github.event_name }}" = "issues" ]; then
            echo "issues=[${{ github.event.issue.number }}]" >> "$GITHUB_OUTPUT"
          else
            LIST=$(gh issue list -R "${{ github.repository }}" --state open --limit 200 \
              --json number,labels,author \
              --jq '[.[] | select(.author.login == "${{ github.repository_owner }}"
                                  or .author.login == "app/github-actions")
                    | select(any(.labels[]; .name == "ai-pr" or .name == "ai-fallito") | not)
                    | .number] | sort | .[0:10]')
            echo "issues=$LIST" >> "$GITHUB_OUTPUT"
          fi

  implement:
    needs: list
    if: needs.list.outputs.issues != '[]' && needs.list.outputs.issues != ''
    runs-on: ubuntu-latest
    timeout-minutes: 60
    strategy:
      max-parallel: 1
      fail-fast: false
      matrix:
        issue: ${{ fromJSON(needs.list.outputs.issues) }}
    env:
      GH_TOKEN: ${{ secrets.GH_PAT }}
      N: ${{ matrix.issue }}
    steps:
      - uses: actions/checkout@v4
        with:
          token: ${{ secrets.GH_PAT }}
          fetch-depth: 0

      - name: Set up Node and pnpm
        uses: actions/setup-node@v4
        with:
          node-version: '22'

      - name: Install dependencies and database
        run: |
          corepack enable
          pnpm install --frozen-lockfile
          cp .env.example .env
          docker compose up -d
          sleep 10
          pnpm db:migrate && pnpm db:seed || true

      - name: Prepare the issue
        run: |
          mkdir -p .ai && echo ".ai/" >> .git/info/exclude
          gh issue view "$N" --json title,body,comments \
            --jq '"TITLE: \(.title)\n\nDESCRIPTION:\n\(.body)\n\nCOMMENTS:\n\([.comments[].body] | join("\n---\n"))"' \
            > .ai/issue.txt
          git checkout -b "ai/issue-$N"

      - name: Gemini implements
        uses: google-github-actions/run-gemini-cli@v0
        with:
          gemini_api_key: ${{ secrets.GEMINI_API_KEY }}
          settings: |
            {
              "coreTools": ["read_file", "read_many_files", "list_directory", "glob",
                            "search_file_content", "write_file", "replace", "run_shell_command"]
            }
          prompt: |
            You are the developer of the Fairhour repository. First read GEMINI.md,
            then .ai/issue.txt: it contains issue #${{ matrix.issue }}, which you must
            fully implement. Dependencies are already installed and Postgres is running.
            Rules:
            - Follow GEMINI.md (and AGENTS.md / CLAUDE.md if present).
            - Only modify the files that are necessary.
            - Add tests, then run typecheck, lint and tests until they all pass.
            - Add a changeset if you changed a published package.
            - Do NOT run git commit, git push, or any gh commands.
            - When done, write a summary of your changes in .ai/summary.md.

      - name: Commit, PR and merge
        run: |
          if git diff --quiet && [ -z "$(git ls-files --others --exclude-standard)" ]; then
            gh issue edit "$N" --add-label ai-fallito
            gh issue comment "$N" --body "The AI produced no changes for this issue."
            exit 0
          fi
          TITLE=$(gh issue view "$N" --json title -q .title)
          git config user.name  "${{ vars.GIT_NAME }}"
          git config user.email "${{ vars.GIT_EMAIL }}"
          git add -A
          git commit -m "$TITLE (#$N)"
          git push -u origin "ai/issue-$N" --force
          SUMMARY=$(cat .ai/summary.md 2>/dev/null || echo "Automated implementation.")
          gh pr create --head "ai/issue-$N" --title "$TITLE" --body "$SUMMARY

          Closes #$N"
          gh issue edit "$N" --add-label ai-pr
          gh pr merge "ai/issue-$N" --squash --delete-branch --auto \
            || gh pr merge "ai/issue-$N" --squash --delete-branch
