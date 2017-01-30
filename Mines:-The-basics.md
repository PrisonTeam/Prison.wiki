> This guide is for the Prison Mines Release Candidate found [here](https://github.com/mc-prison/prisonmines/releases)

Prison 3 introduces some changes to the mines component. At its most basic level, Prison Mines hasn't changed that much but refresh your mind with this handy guide!

## Make a mine

All Prison 3 selections are done using the Selection Tool. This can be obtained using the following command:

    /prison wand

When you've got the Prison selection tool by running that command, select the region of your mine. To create the mine (once you've selected the region) use the command below.

    /mines create <mineName>

(Replacing `<mineName>` with your desired name of the mine). And that's it!

## Add & remove blocks from a mine

To add a block to a mine, use the command below.

    /mines addblock <mineName> <block> <chance>

Replacing:
* `<mineName>` with the name of the mine you wish to add the block to
* `<block>` the full block id of the block (e.g. diamond_block)
* `<chance>` the chance (1-100) of the block appearing in the mine.

Removing a block is even easier!

    /mines delblock <mineName> <block>

## Reset a mine

To reset a mine without having to wait for the reset timer, use the command below.

    /mines reset <mineName>

Again, replacing `<mineName>` with the name of the mine you wish to reset.

## Set the spawn for the mine

This is optional, but is key if you want to use the prison GUI found by typing `/mines`. To do this, move your player to the desired location (looking at the mine) and type the following:

    /mines spawnpoint <mineName>

Replacing `<mineName>` with the name of your mine.

## Move a mine

To move a mine (change it's region) you can use the redefine command as follows.

    /mines redefine <mineName>

Replacing `<mineName>` with the name of your mine.

## Delete a mine

If you don't want your mine anymore, simply delete it using:

    /mines spawnpoint <mineName>

Replacing `<mineName>` with the name of your mine.

That's pretty much all you need to know! Enjoy!