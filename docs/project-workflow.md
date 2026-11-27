# Starting and maintaining a project

## Start a repository
1. Give each independent project its own repository and a short descriptive name.
2. Keep assessed or unfinished work private until publication is appropriate.
3. Copy [the README outline](../templates/PROJECT_README.md) into the project and replace its prompts with real information.
4. Add a suitable .gitignore before adding files. Use [this starting point](../templates/gitignore.example) and tailor it to the project.
5. Keep code, tests, documentation and data instructions separate. Add folders only when they contain useful files.

## Suggested layout
```text
README.md
.gitignore
src/
tests/
docs/
  decisions.md
  results.md
data/
  README.md
```
For a small static website, keeping HTML pages in the root can be simpler.

## Work in small steps
- Track concrete tasks as Issues: describe the problem and what counts as done.
- Use a branch for larger changes and a pull request to review the difference.
- Commit working steps with messages such as "Add CSV validation" or "Document ranking definitions".
- Record why a design or cleaning rule changed.
- Keep tests and setup instructions in step with the code.

## Before sharing
- [ ] README explains what works and what is planned.
- [ ] Setup instructions have been tried from a clean checkout.
- [ ] Test commands and actual results are recorded.
- [ ] Screenshots use sample data and have no personal details.
- [ ] No keys, passwords, local configuration or private records are committed.
- [ ] Dataset sources, licences and download steps are documented.
- [ ] Third party code and assets are attributed.
- [ ] A code licence is chosen only when ownership and intended reuse are clear.
- [ ] Academic publication and AI acknowledgement requirements are checked where relevant.

## For data and machine learning projects
Record the dataset version, cleaning rules, target definition, split strategy, baseline, metrics and limitations. Fit preprocessing on training data only. Keep raw data unchanged and avoid claiming a model is better until it has been evaluated. Explain your own contribution and any AI assistance.
