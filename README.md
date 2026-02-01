# Canfield Solitaire with GWBASIC

This is my earliest project that I still have source code for.  It's a DOS version of [Canfield Solitaire](https://en.wikipedia.org/wiki/Canfield_(solitaire)).

## Prerequisites
You'll need a [DOS emulator](https://dosbox-x.com/) and a copy of [GWBASIC](https://gw-basic.com/Download.html).

## Running
```
GWBASIC 
LOAD "CANFIELD.BAS"
RUN
```

## Commands (Must be ALL CAPS):
| Command | Description                                                                                                                                   | Examples                    |
|---------|-----------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------|
| HT      | Hand to Talon.  This pulls three card from your hand with the last one being face up on the talon (waste pile)                                | HT                          |
| S#      | Stack to Tableau.  This takes the top card from the stack and places it under the last card in the specified tableau                          | S1<br/>S2<br/>S3<br/>S4     |
| T#      | Talon to Tableau.  This takes the visible card talon and places it under the last card in the specified tableau                               | T1<br/>T2<br/>T3<br/>T4     |
| ##      | Tableau to Tableau.  This takes entire stack on the first specified tableau and places it under the last card in the second specified tableau | 12<br/>41<br/>32<br/>14     |
| TF#     | Talon to Foundation.  This takes visible card on the talon and moves it to the specified foundation                                           | HF1<br/>HF2<br/>HF3<br/>HF4 |
| SF#     | Stack to Foundation.  This takes visible card on the stack and moves it to the specified foundation                                           | SF1<br/>SF2<br/>SF3<br/>SF4 |
| #F#     | Tableau to Foundation.  This takes bottom card from the specified tableau and moves it to the specified foundation                            | 1F1<br/>2F3<br/>3F1<br/>3F4 |
                                                                                                       |
