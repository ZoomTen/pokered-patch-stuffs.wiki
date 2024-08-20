```diff
diff --git a/engine/items/town_map.asm b/engine/items/town_map.asm
index a984026..35e3706 100644
--- a/engine/items/town_map.asm
+++ b/engine/items/town_map.asm
@@ -586,6 +586,14 @@ LoadTownMapEntry:
 	ld l, a
 	ret
 
+GetMapName::
+	ld a, e
+	call LoadTownMapEntry
+	ld de, wNameBuffer
+	ld bc, NAME_BUFFER_LENGTH ; TODO: scan until @ only
+	call CopyData
+	ret
+
 INCLUDE "data/maps/town_map_entries.asm"
 
 INCLUDE "data/maps/names.asm"
diff --git a/engine/menus/main_menu.asm b/engine/menus/main_menu.asm
index df9f523..9fd37df 100644
--- a/engine/menus/main_menu.asm
+++ b/engine/menus/main_menu.asm
@@ -357,21 +357,29 @@ CableClubOptionsText:
 DisplayContinueGameInfo:
 	xor a
 	ldh [hAutoBGTransferEnabled], a
-	hlcoord 4, 7
-	ld b, 8
+	hlcoord 4, 6
+	ld b, 10
 	ld c, 14
 	call TextBoxBorder
-	hlcoord 5, 9
+; show map legend
+	ld a, [wCurMap]
+	ld e, a
+	farcall GetMapName
+	hlcoord 5, 8
+	ld de, wNameBuffer
+	call PlaceString
+; show normal info
+	hlcoord 5, 10
 	ld de, SaveScreenInfoText
 	call PlaceString
-	hlcoord 12, 9
+	hlcoord 12, 10
 	ld de, wPlayerName
 	call PlaceString
-	hlcoord 17, 11
+	hlcoord 17, 12
 	call PrintNumBadges
-	hlcoord 16, 13
+	hlcoord 16, 14
 	call PrintNumOwnedMons
-	hlcoord 13, 15
+	hlcoord 13, 16
 	call PrintPlayTime
 	ld a, 1
 	ldh [hAutoBGTransferEnabled], a
@@ -382,22 +390,30 @@ PrintSaveScreenText:
 	xor a
 	ldh [hAutoBGTransferEnabled], a
 	hlcoord 4, 0
-	ld b, $8
-	ld c, $e
+	ld b, 10
+	ld c, 14
 	call TextBoxBorder
 	call LoadTextBoxTilePatterns
 	call UpdateSprites
+; show map legend
+	ld a, [wCurMap]
+	ld e, a
+	farcall GetMapName
 	hlcoord 5, 2
+	ld de, wNameBuffer
+	call PlaceString
+; show normal info
+	hlcoord 5, 4
 	ld de, SaveScreenInfoText
 	call PlaceString
-	hlcoord 12, 2
+	hlcoord 12, 4
 	ld de, wPlayerName
 	call PlaceString
-	hlcoord 17, 4
+	hlcoord 17, 6
 	call PrintNumBadges
-	hlcoord 16, 6
+	hlcoord 16, 8
 	call PrintNumOwnedMons
-	hlcoord 13, 8
+	hlcoord 13, 10
 	call PrintPlayTime
 	ld a, $1
 	ldh [hAutoBGTransferEnabled], a
```