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
    
    первый коммит
        git add .
        git commit -m "Add learning journal"
        git push 

    Установил в VS Code
        Live Server — открывает HTML-файл в браузере с автоперезагрузкой при сохранении. Заложена на этап вёрстки, ставим сейчас.
        Prettier — автоформатирование. В настройках включите «Format on Save».
        ESLint — пока не нужен, но пусть будет с первого дня.
        GitLens - показывает, кто и когда менял строки. Наука о git через него становится наглядной.

    Минимальная конфигурация tmux
        set -g mouse on
        set -g history-limit 10000
        set -g default-terminal "tmux-256color"

    Горячие клавиши zshrc
        alias gs="git status"
        alias ga="git add"
        alias gc="git commit -m"
        alias gp="git push"
        alias gl="git log --oneline --graph --decorate"
    
    Применил: source ~/.zshrc и tmux source-file ~/.tmux.conf.

    Раскладка на будущее: окно 1 — код/редактор, окно 2 — git, окно 3 — сервер. Пока достаточно просто уметь создавать и переключать окна.       

    Знакомство с LazyVim
        режим вставки клавиша i 
        выход клавиша Esc   
        сохранить :w 
        выйте :q 

Не получилось:



06.12.2026
Настроил:
    создал ветку для сегодняшнего урока
        git checkout -b html-intro

    сделал коммит
        git commit -am "Add note about HTML"

    Сделал изменения, но не делал новый коммит. Вместо этого «подтянул» исправление в предыдущий коммит:
        git commit --amend --no-edit

    Добавил ещё одну строку в log.md: «Откат теста», сохранил и коммитнул 
        git commit -am "Test revert"




Не получилось:
