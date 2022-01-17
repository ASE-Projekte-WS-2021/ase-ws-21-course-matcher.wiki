# Git workflow

**Branches:**
- master
- develop
- feature/**

<br>

**Create Feature Branch:**
- New branch from develop 
- E.g. Name "feature/#1-implement-login" (Start with feature/<<issue-number>>-issue-name)

<br>

**Commit Messages:**
- #_issue-number_ description in simple past

<br>

**Workflow:**
- master branch equal to production env, APK and Releases get build from that branch
- develop used to combine feature branches and testing new releases before production 
- feature branches are used to develop new features

<br>

**Rules:**
- master and develop should always have a clean codebase and working unit tests
- Commits/Merge on master or develop always need to leave a working application behind (Feature Branches can't work)
- Merge request are always reviewed by another person before being merged


**Reviews:**
- Reviewers: Erik, Michi, Markus, Nici, Tina
- Check Code Quality
- Test APK and find Bugs
- Logs / Magic Numbers / marked statements in IDE / ...
- Sth. found: Comment in Github
