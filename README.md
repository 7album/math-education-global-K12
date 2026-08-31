math-education-global-K12
=========================

This repository contains a comprehensive collection of reports on K-12 mathematics education worldwide (Traditional Chinese - zh-TW). Contents include:

- country_<name>_syllabus_excerpt_zh-TW.md : Syllabus excerpts and annotations per country
- sr_<teaching_method>_systematic_review_zh-TW.md : Systematic review reports per teaching method
- report_math_education_global_K12_zh-TW.md : Main consolidated report (initial draft)
- templates/ : templates for syllabus excerpt and systematic review
- sources/ : logs and snapshots of original sources (to be populated)

How to push to GitHub (recommended safe flow)
-------------------------------------------
1. Ensure GitHub CLI (gh) is installed and you are logged in: gh auth login
2. On your machine, clone or create the target repo, then copy these files into it and push. Example:

# Create a new repo on GitHub (run locally):
# gh auth login
# gh repo create your-username/math-education-global-K12 --public --confirm
# cd math-education-global-K12
# cp -r /path/to/local/math-education-global-K12/* ./
# git add .
# git commit -m "Initial import: math education reports"
# git push -u origin main

Or, if you already have a repo, clone it and copy files in, then commit & push.

Files are prepared in this folder. Execute the commands above on your machine to publish to GitHub.
