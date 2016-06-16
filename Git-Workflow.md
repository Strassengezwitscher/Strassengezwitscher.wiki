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

    `git push -u origin issue-[ISSUE_NUMBER]/[DESCRIPTION_ISSUE]`

1. Pull-Request stellen über Github, einem Teammitglied zuweisen und ISSUE_NUMBER in der Beschreibung für Crosslink erwähnen

1. Feedback zu Pull-Request einarbeiten

1. Aktuellen Develop-Branch in den Feature-Branch ziehen (via rebase oder merge)
   - `git merge develop` (nur wenn am Ende gesquashed wird) oder `git rebase develop`
   - push 

1. Über Github-Interface mergen (Assignee)
   - Wenn Pull Request zu einem Commit zusammengefasst werden soll: **Merge & Squash** verwenden
   - Ansonsten ein einfaches **Merge** verwenden


