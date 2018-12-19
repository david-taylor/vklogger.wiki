# Welcome to the vklogger wiki!

The intention is to recreate the functionality of the existing vklogger.com site. The look/feel of it initially will be similar but the code behind it will be fresh.

## Functions:
### 1. Forum
This is a vanilla PHPBB board kept to the current stable distribution. Adam is yet to identify if any mods or styles have been added.
### 2. Spotter
This is in the lower portion of the page showing the last n spots (UTC, from, to, mode, etc) and at the bottom is an area to submit transmissions spotted.
### 3. Logger
This contains 4 separate pages being 23cm & above, 2m & 70cm, 6m, LF-MF-HF. The look & feel of the four pages are similar so a page framework could be implemented.
Within each page is 6 sections. The top half is a chat function. The bottom half has a logging function & display with whois online & scrolling forum activity subject status with a dx path and path search function on the right..

    Current overall layout: (no apologies for ASCII art)
    +---------------------------------------------------------------------------------+
    |   Title line                                                                    |
    +---------------------------------------------------------------------------------+
    |   Chat title                                                                    |
    +---------------------------------------------------------------------------------+
    |   Chat menu                                                                     |
    +---------------------------------------------------------------------------------+
    |   Chat input                                                                    |
    +---------------------------------------------------------------------------------+
    |   Multiple scrolling chat lines                                                 |
    |                                                                                 |
    |                                                                                 |
    +---------------------------------------------------------------------------------+
    |   Forum notice                                                                  |
    +--------------------------------------------------------+------------------------+
    |   Activity notice                                      |  Users online          |
    +--------------------------------------------------------+------------------------+
    |   Multiple spotting log lines                          |  Recent forum topics   |
    |                                                        |                        |
    |                                                        |                        |
    +--------------------------------------------------------+------------------------+
    |                                                        |  DX Path map           |
    |                                                        |                        |
    |                                                        |                        |
    |                                                        +------------------------+
    |                                                        |  Bearing & Distance    |
    |                                                        |  Calculator            |
    |                                                        |                        |
    |                                                        +------------------------+
    |                                                        |  On Demand Tools       |
    +--------------------------------------------------------+------------------------+
    |    Submit Spot input                                                            |
    +---------------------------------------------------------------------------------+