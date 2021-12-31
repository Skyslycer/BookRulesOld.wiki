**prefix:** Prefix showing on all commands (except /bookrules)

**accept-text:** Text on the last page of the book

**accept-button:** Text on the button placeholder and trigger for /acceptrules

**decline-button:** Text on the button placeholder and trigger for /declinerules

**kick-text:** The kick message when a player declines the rules

**no-permission:** Message when a player doesn't have permissions for a command.

**accept-message:** Message sent when a player accepts the rules

**already-accepted-message:** Message sent when a player tries to accept the rules while he already accepted them

**use-permissions:** Should the permission bookrules.rules be enabled?

**debug-mode:** If enabled, outputs useful information about what the plugin does

**storage-method:** The storage method. Either `local` or `mysql`.

**mysql:**
`host`: The IP of the MySQL server
`port`: The port of the MySQL server
`username` and `password`: Login credentials
`database`: The database name
`prefix`: The table prefix

**content:** Set the pages: For each page, you put the next number like in the default config. For each line in a page, you put a 

`- 'and here the line'.` 

If the line doesn't fit, it will still be put in the next line in the book. Just look and the defaults, there you can see it better.

The plugin supports **PlaceholderAPI** in the following strings: accept-text, kick-text, and content (the pages in the book).