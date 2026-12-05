 05.12.2026
Настроил:   
    Установил 
        git, node, pnpm, fnm, code, tmux

    Настроил  Git config
        git config --global user.name "Ваше Имя"
        git config --global user.email "почта@пример.com"
        git config --global init.defaultBranch main

    Подключилд аутентификацию по ssh
        ssh-keygen -t ed25519 -C "ваша почта"
        cat ~/.ssh/id_ed25519.pub

    Проверил 
        ssh -T git@github.com

    Создал репозиторий learning-journal
        На GitHub: кнопка New repository, имя learning-journal, галочка «Add a README», создать.

    Клонировал  себе в терминал 
        mkdir -p ~/dev && cd ~/dev
        git clone git@github.com:ВАШ_НИК/learning-journal.git
        cd learning-journal

Не получилось: