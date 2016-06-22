As previously stated, Prison is multi-platform and therefore has a unique project structure. Each module (prison-mines, prison-ranks, prison-shops, and prison-cells) are able to run on both Sponge and Spigot. 

This page outlines each part.

### prison-core

Prison-core is where most of the feature code lives. It also contains the interfaces that are implemented by the implementations. Additionally, it contains all of Prison's unit tests. If you are not going to be working on a Prison implementation, you will be doing most of your coding in here.

### prison-mines

Prison-mines is the mines module. It exports to `PrisonMines.jar`. All the code for mines goes in here.

### prison-ranks

Prison-ranks is the ranks module. It exports to `PrisonRanks.jar`. All the code for ranks goes in here.

### prison-shops

Prison-shops is the shops module. It exports to `PrisonShops.jar`. All the code for shops goes in here.

### prison-cells

Prison-cells is the cells module. It exports to `PrisonCells.jar`. All the code for cells goes in here.

### prison-spigot

Prison-spigot is home to the Spigot implementation of prison-core.

### prison-sponge

Prison-sponge is home to the Sponge implementation of prison-core.