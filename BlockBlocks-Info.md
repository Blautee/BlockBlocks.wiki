# BlockBlocks

BlockBlocks allows you to manage the placement of certain blocks in certain worlds. It can be used to avoid problems with backwards compatibility.

The default block blacklist contains all blocks from the 1.19 update. You can add blocks to the list in the config.yml by putting their uppercase material name in the "blacklist_blocks" list following the scheme of the already existing blocks.

To add a world you can either use the command /blockblocks toggle for the current world you are standing in, or you can add its name to the list in the config.yml.

Reload the plugin with /blockblocks reload!

There are permissions you can change!
An admin permission, which allows the usage of the command. It defaults to "zf.bb.admin". There is also a bypass command, which allows the bypass of the blacklists. It defaults to "zf.bb.bypass".

You also can change the user outputs. These settings are in the config.yml in the "lang" section. Change the prefix according to your preferences or translate the outputs as you wish. Colorcodes can be used, as long as you stick with the '&'.