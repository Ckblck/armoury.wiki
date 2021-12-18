**1.** The library must be initialized. This is normally done within your plugin's `onEnable` method.

   ```Java
   @Override
   public void onEnable() {
       Armoury armoury = new Armoury(this);

       armoury.start();
   }
   ```


**2.** You may listen to the events in two alternative ways:
   * By listening to the event:

     ```Java
     Listener listener = new Listener() {
         @EventHandler
         public void onArmorModification(PlayerArmorChangeEvent event) {
             Player player = event.getPlayer();
                
             // ... further code
         }
     };

     Bukkit.getPluginManager().registerEvents(listener, this);
     ```

   * By registering a hook:

     ```Java
     // ... previous code

     armoury.start();

     ApiDispatcher dispatcher = armoury.getDispatcher();

     dispatcher.hook(this, ((player, wornArmor) ->
             Bukkit.broadcastMessage(
                     String.format("Player %s has had his armor modified!",
                             player.getName()
                     )
             )
     ));
     ```
     > Note: it is not needed to use `ApiDispatcher#unhook()` when the plugin disables.