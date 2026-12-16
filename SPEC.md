This is a program for orgainizing storage data of user

# Definitions
Treasury - directory with Crates and treasury.json
Crate - data container with manifest.json, name is build as: `${uuid}-{alias}
uuid - tvelve characters unikue uuid to identify crate

# Description

It operates or something named treasury and crates
Treasury is an directory on remote host accessed via SMB or a directory on mounted usb device
Each trasury have treasury.json metadata file which stores its metadata:
- description: user provided additional description

In each treasury can have following elements:
- crates, recognized by uuid prefix in its name
- any other files or directories which do not match crate name are considered as clutter and this trazorejo is marked as dirty

In treasury there are directories called crates. Crate is:
- top level not embedable storage unit (made of directory and manifest.json)
- it contains manifest.json file which stores program specific metadata
- it can contain any user files and directories
- each created Crate gets lifetime uuid and editable editional name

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
Mostly dark themed with customizable accent color (default alien green)

First column - trazaneros and crates:
    tabbed panel:
        each tab is connected Treasry
        connect button which allows to select existing treasury.json to connect
        context menu:
            disconnect
        posibility to create new Crate:
            system selection window where user select directory in which treasury.json will be created
                if directory is not empty then it will warn
            gives new unique uuid
            assigns color from palette
            allows to set alias
            after creation list of Crates should be refreshed so new Crate will be visible
    each tab displays given Treasury:
        actions:
            give report of crates disk usage
        filter field to filter Crates by name (x to clear)
        list of Crates in given Treasury:
            after click given Crate is open and displayed in Second Column
            actions:
                allows to like given crate
                send to bottom - sends crate to bottom of list

Second Column - Crate content
    actions:
        create directory
        take from url: possibility to paste url and it will download file and place in given directory in Crate
            regular files
            youtube download
                choose video quality or audio only
    context menu:
        allows to delete given element
    Displays navigable filestructure of given Crate
    limits navigation only to Crate

Third column - file info viewer:
    displays info about clicked file (it can either be from current Crate or from filesystem)
        - it should use create color for bg if opened from Crate) or standard ui color if opened from filesystem
    displays known metadata depending on type
    display actions:
        delete
        take to Crate - (if clicked from system; action moves to Crate and deletes from filesystem)
            if image then it should offer to crop or reduce size
            cancel or take to confirm
        move to other Crate
        when clicked on directory then option to separate it as new crate

## Definitions
Treasury - directory with Crates and treasury.json
Crate - data container with manifest.json, name is build as: `${uuid}-{alias}
uuid - tvelve characters unikue uuid to identify crate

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
