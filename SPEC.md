This is a program for orgainizing storage data of user

It operates or something named trazorejo (trasury in esperanto)
Trazorejo is an directory remote host accessed via SMB or a directory on mounted usb device
Each trazorejo have trazorejo.json metadata file which stores its metadata:
- alias: trazorejo alias used in ui
- description: user provided additional description

In each trazorejo can be fallowing elements:
- crates, recognized by uuid prefix in its name
- any other files or directories which do not match crate name are considered as clutter and this trazorejo is marked as dirty

In trazorejo there are directories called crates. Crate is:
- top level not emebdable storage unit (as directory)
- it contains manifest.json file which stores program specific metadata
- it can contain any user files and directories
- each created Crate gets lifetime uuid

## metadata.json
- version - info about manifest version, if not mentioned it is 1
- banner - object with:
    - backroundColor - configurable color of crate banner
    - text - configurable text on banner
- stats - object with:
    - isFavorite
    - likesCount - count of cliked likes

## technology
- electron js app

## project filestructure
src/ - main source codes
index.js main run file


## Ui description
- left side:
    tabbed panel:
        each tab is connected trazorejo
        connect button which allows to select existing trazorejo.json
        context menu:
            disconnect
        possibility to create new crate:
            gives new unique uuid
            assigns color from palette
            alllows to set alias
    action:
        give report of crates directory usage
    view displays list of crates in given trazorejo
        allows to like kiven crate
        after click given trazorejo is open and displayed as directory structure viewer
        actions:
            take from url: possibility to paste url and it will download file and place in given directory in crate
                regular files
                youtube download
                    choose selection
                    audio only
- center side:
    displays info about clicked file (it can either be from current crate or from filesystem)
        - it should use create color for bg if opened from crate) or standard ui color if opened from filesystem
    displays known metadata depending on type
    display actions:
        delete
        take to trazorejo (if clicked from system; action moves to trazorejo and deletes from filesystem)
            if image then it should offer to crop or reduce size
            cancel or take to confirm
        move to other box
        when clicked on directory then option to separate it as new crate
- right side:
    tabbed panel:
        different opened directories
    view displays nawigable filestructure


## organizational features
* możliwość oznaczenia pliku jako do usunięcia po jakiejś dacie i potem możliwosz poszukania plików do usunięcia
* possibility to paste image from clipboard and it will be saved in Box
