# Git Workflow

1. Die neusten Änderungen vom Develop-Branch pullen

    `git checkout develop`

    `git pull --rebase`

1. Neuen Feature-Branch anlegen

    `git checkout -b issue-[ISSUE_NUMBER]/[DESCRIPTION_ISSUE]`

1. Work Work Work

1. Tests & Linter ausführen

    `python manage.py test && gulp lint`

1. Feature-Branch pushen

    `git push origin issue-[ISSUE_NUMBER]/[DESCRIPTION_ISSUE]`

1. Pull-Request stellen über Github, einem Teammitglied zuweisen und ISSUE_NUMBER in der Beschreibung für Crosslink erwähnen

1. (Feedback zu Pull-Request einarbeiten)

1. Develop-Branch aktualisieren und in Feature-Branch mergen

    `git checkout develop`

    `git pull --rebase`

    `git checkout issue-[ISSUE_NUMBER]/[DESCRIPTION_ISSUE]`

    `git merge develop`

1. Commits per Squash auf einen Commit reduzieren. Commit-Message sollte Issue-ID enthalten.

    `git rebase -i [commit_id]`

1. Gesquashten Commit pushen

    `git push origin issue-[ISSUE_NUMBER]/[DESCRIPTION_ISSUE] -f`

1. Über Github-Interface mergen


