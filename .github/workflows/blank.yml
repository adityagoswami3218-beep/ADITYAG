name: Update Commit

on:
  workflow_dispatch:
    inputs:
      message:
        description: "Commit message"
        required: true
        default: "Sync JARVIS profile data"

jobs:
  commit:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4

      - name: Update data file
        run: |
          mkdir -p JARVIS-Android/app/src/main/res/values
          cat <<EOF > JARVIS-Android/app/src/main/res/values/sync_meta.xml
          <?xml version="1.0" encoding="utf-8"?>
          <resources>
              <string name="last_sync">$(date -u +"%Y-%m-%dT%H:%M:%SZ")</string>
          </resources>
          EOF

      - name: Commit and push
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add JARVIS-Android/app/src/main/res/values/sync_meta.xml
          git commit -m "${{ github.event.inputs.message }}" || exit 0
          git push
          
