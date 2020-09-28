`ambience.json` is a file used by Project Ambience for pack configuration.

## Format

<pre>
🔹 root object
  ┕━🔹 <b>config</b>: The config of Project Ambience.
    ┕━🔹 <b>data_pack_meta</b>: The data pack metadata following <a href="https://minecraft.gamepedia.com/Tutorials/Creating_a_resource_pack#Creating_an_MCMETA_file">pack.mcmeta format</a>.
    ┕━🔹 <b>resource_pack_meta</b>: The resource pack metadata following <a href="https://minecraft.gamepedia.com/Tutorials/Creating_a_resource_pack#Creating_an_MCMETA_file">pack.mcmeta format</a>.
  ┕━📜 <b>channels</b>: The used channels.
    ┕━💬 <b>score_name</b>: The name used for the scoreboards. Must be at most 16 characters long.
    ┕━💬 <b>display_name</b>: The name that will be displayed.
    ┕━💬 <b>type</b>: Can be the following values: music, ambient_loop, ambient & event_sound. See also <a href="https://github.com/The-Brook/project-ambience/wiki/Channels">Channels</a>.
  ┕━📜 <b>sounds</b>: The sounds that will be loaded.
    ┕━🔹 A sound.
      ┕━💬 <b>file</b>: The relative to the file from the musics/ directory.
      ┕━💬 <b>title</b>: The title of the sound. Use this for music title.</title>
      ┕━💬 <b>author</b>: The author of the sound. Use this to credit the author of the sounds/musics.</title>
      ┕━💬 <b>channel</b>: The score name of a channel.
      ┕━📜 <b>predicates</b>: The predicates that should trigger the sound.</title>
        ┕━💬 The relative path from the predicates/ directory.
</pre>