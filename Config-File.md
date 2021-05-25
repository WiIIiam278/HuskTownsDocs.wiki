This page contains an annotated version of the `config.yml` file that should show you how to configure your plugin.

## Config.yml
```yml
language: 'en-gb' # Language file to use
data_storage_options:
  storage_type: 'SQLite' # Database storage type; mySQL or SQLite. Cross-server requires mySQL.
  mysql_credentials: # Fill in your mySQL credentials here if you are using it.
    host: 'localhost'
    port: 3306
    database: 'HuskTowns'
    username: 'root'
    password: 'pa55w0rd'
    params: '?autoReconnect=true&useSSL=false'
  table_names: # Table names for the database. Do not change unless you know what you're doing.
    player_table: 'husktowns_players'
    towns_table: 'husktowns_towns'
    claims_table: 'husktowns_claims'
    locations_table: 'husktowns_locations'
bungee_options:
  enable_bungee_mode: false # Whether or not to enable cross-server functionality
  server_id: 'server' # ID of this server on the bungee network (e.g "lobby")
  cluster_id: 0 # Cluster ID for multi-cluster support. Do not change unless you know what you're doing.
general_options:
  enable_town_chat: true # Whether or not to enable the town chat function
  invite_expiry: 120 # How long invites last before they become invalid after being sent
  teleport_warmup_secs: 5 # How many seconds of warmup before teleport. If you're using HuskHomes, control this in your HuskHomes config.
  teleport_warmup_sound: BLOCK_NOTE_BLOCK_BANJO # Teleport countdown sound
  teleport_complete_sound: ENTITY_ENDERMAN_TELEPORT # Teleport complete sound
  teleport_cancel_sound: ENTITY_ITEM_BREAK # Teleport cancel sound
  claim_inspection_tool: 'stick' # Tool you right click with to inspect claims
  admin_town_name: 'Administrators' # Name of the admin town. Make sure this is the same on all servers if you're running this cross-server.
  admin_town_color: '#ff7e5e' # Colour of admin claims
  set_town_spawn_in_first_claim: true # When making your first claim as a town, have the spawn be automatically set
  prohibited_town_names: # Text that town names CANNOT contain
    - admin
  unclaimable_worlds: # Worlds on your server which you cannot claim land on.
    - world_nether
    - world_the_end
explosion_damage_options:
  disable_explosions_in_claims: true # Whether or not things can go boom in claims.
  allow_explosions_in_farm_chunks: true # Whether or not things can go boom in farm chunks
  claimable_worlds_explosion_rule: ABOVE_SEA_LEVEL # Controls where things can go boom in worlds you can claim in: EVERYWHERE, NOWHERE, ABOVE_SEA_LEVEL
  unclaimable_worlds_explosion_rule: EVERYWHERE # Controls where things can go boom in worlds you cannot claim in (unclaimable_worlds): EVERYWHERE, NOWHERE, ABOVE_SEA_LEVEL
pvp_options:
  block_pvp_in_claims: true # Whether to disable PvP in claims
  block_friendly_fire: true # Whether to disable PvP between town members
  block_pvp_outside_claims: true # Whether to disable PvP outside claims on claimable worlds
  block_pvp_in_unclaimable_worlds: false # Whether to disable PvP in worlds you cannot claim in (unclaimable_worlds)
integrations:
  economy:
    enabled: true # Enable economy integration? Requires vault.
    town_creation_cost: 150.0 # How much it costs to make a town.
    welcome_message_cost: 0.0 # How much it costs to change the town welcome message.
    farewell_message_cost: 0.0 # How much it costs to change the town farewell message.
    town_set_spawn_cost: 50.0 # How much it costs to set the town spawn.
    town_rename_cost: 100.0 # How much it costs to rename a town.
    deposit_notification_threshold: 0.01 # Percentage value of your town's coffers needed to increase by to send a notification that a player deposited (stops annoying spam deposit messages)
  huskhomes:
    enabled: true # Enable HuskHomes integration? Requires HuskHomes.
    block_sethome_in_other_towns: true # If using HuskHomes, block other players setting home in your town?
  dynmap:
    enabled: true # Enable Dynmap integration? Requires Dynmap.
    use_town_colors: true # Use town colours on Dynmap?
    default_town_color: '#4af7c9' # If not using town colours, what colour to use instead
    claim_fill_opacity: 0.5 # Opacity of claims on Dynmap
    claim_stroke_opacity: 0 # Opacity of claim borders on Dynmap
    claim_stroke_weight: 1 # Thickness of claim borders on Dynmap
  bluemap:
    enabled: true # Enable BlueMap integration? Requires BlueMap.
town_levelling:
  level_deposit_requirements: # Coffer deposit requirements to reach each level
    - 0.0 # Level 1
    - 500.0 # Level 2
    - 2500.0 # Level 3
    - 5000.0 # Level 4
    - 10000.0 # Level 5..etc
    - 15000.0
    - 30000.0
    - 50000.0
    - 75000.0
    - 100000.0
    - 200000.0
    - 300000.0
    - 400000.0
    - 500000.0
    - 750000.0
    - 1000000.0
    - 2500000.0
    - 5000000.0
    - 10000000.0
    - 50000000.0
  level_max_claims: # Maximum claims towns can make at each level.
    - 10 # Level 1
    - 15 # Level 2
    - 20 # Level 3
    - 25 # Level 4
    - 50 # Level 5.. etc
    - 60
    - 75
    - 80
    - 80
    - 100
    - 125
    - 150
    - 175
    - 200
    - 250
    - 300
    - 400
    - 500
    - 600
    - 700
  level_max_members: # Maximum members towns can have at each level.
    - 8 # Level 1
    - 10 # Level 2
    - 15 # Level 3
    - 20 # Level 4
    - 25 # Level 5.. etc
    - 30
    - 30
    - 30
    - 30
    - 50
    - 50
    - 50
    - 50
    - 50
    - 75
    - 75
    - 75
    - 100
    - 100
    - 100
```