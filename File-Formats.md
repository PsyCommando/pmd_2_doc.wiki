List of file formats, and files with unique formats/purposes used in the game and link to the appropriate page.
The name of each formats is usually based on the first 4 characters in the file's header, or it's file extension.

## General Purpose
* [[SIR0]] : Wrapper for translating pointer addresses of wrapped data.
* [[AT4PX]] : Image data compressed container.
* [[AT4PN]] : Image data compressed container.
* [[PKDPX]] : Misc data compressed container.

## Graphics

### Sprites
* [[WAN]]: General purpose sprite data
* [[WAT]]
* _/MONSTER/_[[m_attack.bin]] : 
* _/MONSTER/_[[m_ground.bin]] : Entity sprites to use outside dungeons.
* _/MONSTER/_[[monster.bin]]  : 

### Effects
* [[WTE]]
* [[WTU]]
* [[WBA]]
* _/EFFECT/_[[effect.bin]]

### Backgrounds/Tilemaps
* [[BMA]]
* [[BPL]]
* [[BPC]]
* [[BPA]]
* [[BGP]]
* _/DUNGEON/_[[dungeon.bin]]

### Fonts
* _/FONT/_[[kanji.dat]]
* _/FONT/_[[kanji_b.dat]]
* _/FONT/_[[kanji_rd.dat]]
* _/FONT/_[[kanji.dic]]
* _/FONT/_[[markfont.dat]]
* _/FONT/_[[markfont.pal]]
* _/FONT/_[[stafffont.dat]]
* _/FONT/_[[stafffont.pal]]
* _/FONT/_[[te_dic.bin]]
* _/FONT/_[[te_sdic.bin]]

### UI
* _/FONT/_[[kaomado.kao]] : Entity portraits for dialogue and menu.
* _/FONT/_[[cursor*.wan]] : UI cursor sprite.
* _/FONT/_[[frame*.wte]] : UI frame border styles.
* _/FONT/_[[page_*.wan]]
* _/FONT/_[[pagewait.wan]]
* _/FONT/_[[rankmark.w16]]

## Audio
* [[SWDL]] : Sample data.
* [[SMDL]] : Sequenced music.
* [[SEDL]] : Sequenced sound effects.

## Scripting
* [[LSD]] : Cutscene script lists(?). 
* [[SSB]] : Script functions.
* [[SSA]] : Actor script data.
* [[SSE]] : Scripted scene contents data.
* [[SSS]] 
* _/SCRIPT/COMMON/_[[unionall.ssb]] : Main script file.

## Statistics
### Items
* _/BALANCE/_[[item_p.bin]] : Base Item Data
* _/BALANCE/_[[item_s_p.bin]]
* _/BALANCE/_[[st_i2n_j.bin]]
* _/BALANCE/_[[st_m2n_j.bin]]
* _/BALANCE/_[[st_n2m_j.bin]]
* _/SYNTH/_[[synth.bin]] : Item synthesis shop data
### Moves
* _/BALANCE/_[[waza_p.bin]]: In-dungeon move effects data
* _/BALANCE/_[[waza_p2.bin]]
### Pokemon Data
* _/BALANCE/_[[m_level.bin]] : Pokemon level-up data
### Entities Data
* _/BALANCE/_[[monster.md]] : Entity data for each spawnable pokemon in dungeon + unique cutscene entities.
### Dungeon Generation Data
* _/BALANCE/_[[mappa_s.bin]] (sora/sky?) : Dungeon gen level data, spawn lists, etc
* _/BALANCE/_[[mappa_t.bin]] (toki/time?)
* _/BALANCE/_[[mappa_y.bin]] (yami/darkness?)
* _/BALANCE/_[[mappa_gs.bin]] (sora/sky?) : Tileset for each floors in dungeons
* _/BALANCE/_[[mappa_gt.bin]] (toki/time?)
* _/BALANCE/_[[mappa_gy.bin]] (yami/darkness?)
* _/BALANCE/_[[fixed.bin]] : Fixed layout dungeon floors definition.
### Generic Text
* _/MESSAGE/_[[text_*.str]] : User interface and in-dungeon text.


