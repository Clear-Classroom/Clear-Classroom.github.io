# Clear Classroom website

GitHub Pages / Jekyll. Keep Pages configured to deploy from main / root.
IMPORTANT: Delete the old `.nojekyll` file from the repository once, or Jekyll will not process these templates.

## Editing
- `_config.yml`: support email and site name.
- `_data/apps.yml`: Classroom Librarian status, price, Store URL.
- `_includes/`: shared header, footer, product card and product navigation.
- `_layouts/default.html`: shared page shell.
- `assets/style.css`: styling.
- `librarian/privacy.html`: pre-release privacy notice; review before launch.
- `librarian/release-notes.html`: release history.

Keep the YAML front matter (between the two --- lines) on each page. GitHub Pages builds the HTML; opening the source directly in a browser will not render templates.

After edits, commit and push only changed files. Check the Pages deployment and live links. No custom analytics or contact forms added.
