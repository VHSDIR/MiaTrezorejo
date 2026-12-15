This is a program for orgainizing storage data of user

It operates or something named trazorejo (trasury in esperanto)
Trazorejo is an directory on remote host accessed via SMB or a directory on mounted usb device
Each trazorejo have trazorejo.json metadata file which stores its metadata:
- alias: trazorejo alias used in ui
- description: user provided additional description

In each trazorejo can be fallowing elements:
- crates, recognized by uuid prefix in its name
- any other files or directories which do not match crate name are considered as clutter and this trazorejo is marked as dirty

In trazorejo there are directories called crates. Crate is:
- top level not emebdable storage unit (made of directory and manifest.json)
- it contains manifest.json file which stores program specific metadata
- it can contain any user files and directories
- each created Crate gets lifetime uuid

## Definitions
uuid - tvelve characters unikue uuid to identify crate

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

Four columns UI, with adjustable widths.
A little bit oldchool web look inspired by cda.pl

First column - trazaneros and crates:
    tabbed panel:
        each tab is connected trazorejo
        connect button which allows to select existing trazorejo.json to connect
        context menu:
            disconnect
        posibility to create new crate:
            system selection window where user select directory in which trezarejo.json will be created
                if directory is not empty then it will warn
            gives new unique uuid
            assigns color from palette
            allows to set alias
            after creation list of crates should be refreshed so new crate will be visible
    each tab displays given trazanero:
        actions:
            give report of crates disk usage
        filter field to filter crates by name (x to clear)
        list of crates in given trazorejo:
            after click given trazorejo is open and displayed in Second Column
            actions:
                allows to like given crate
                send to bottom - sends crate to bottom of list

Second Column - crate content
    actions:
        create directory
        take from url: possibility to paste url and it will download file and place in given directory in crate
            regular files
            youtube download
                choose video quality or audio only
    context menu:
        allows to delete given element
    Displays navigable filestructure of given crate
    limits navigation only to crate

Third column - file info viewer:
    displays info about clicked file (it can either be from current crate or from filesystem)
        - it should use create color for bg if opened from crate) or standard ui color if opened from filesystem
    displays known metadata depending on type
    display actions:
        delete
        take to trazorejo - (if clicked from system; action moves to trazorejo and deletes from filesystem)
            if image then it should offer to crop or reduce size
            cancel or take to confirm
        move to other box
        when clicked on directory then option to separate it as new crate

Forth column - filesystem viewer:
    tabbed panel:
        different opened directories
        context menu:
            close
            duplicate tab
    view displays navigable filestructure, all files and directories


## organizational features
* możliwość oznaczenia pliku jako do usunięcia po jakiejś dacie i potem możliwosz poszukania plików do usunięcia
* possibility to paste image from clipboard and it will be saved in Box
