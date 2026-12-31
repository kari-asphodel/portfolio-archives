# The Portfolio Archives

Standalone COS119 portfolio validation and Markdown submission portal, configured for term 2701. No backend, login, or tokens.

## Deploy
Create a repository named `portfolio-archives`, upload all files at the root, and enable Settings → Pages → Deploy from a branch → main → /(root). Open the published URL. For local testing use `python3 -m http.server 8000` in this folder and visit `http://localhost:8000`; opening index.html directly will not load modules/config reliably.

## Term updates
Edit `config/course.json` to change the course, term, required files, manual checklist or reflection prompts. Validation selectors match the updated COS119 starter HTML; substantial custom layouts may need manual review. The validator inspects main at a specific commit, not dev. GitHub unauthenticated API limits are shared by IP; 403/429 and network errors are unverified, not automatic grading failures. The Pages API may require authentication. Live deployment, external links, video playback, visual design and content quality require manual review. The report is student-generated and editable, not authenticated evidence. No data is stored by the portal or sent to an instructor; repository requests go to GitHub. Do not add access tokens.

## Student workflow
Enter your name and both URLs, validate, correct issues and revalidate, complete manual review and all four reflections, download Markdown and submit in FSO. Download anyway remains available for unresolved checks. No grading weights are changed (35% functionality/workflow, 50% content, 15% reflection).
