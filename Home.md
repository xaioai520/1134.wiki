[17:15:13] [Server thread/INFO] [ProjectE]: Found 142 Recipes of Type class yuuto.enhancedinventories.RecipeImprovedChest
[17:15:13] [Server thread/INFO] [ProjectE]: Found 17 Recipes of Type class moreinventory.recipe.RecipePouch
[17:15:13] [Server thread/INFO] [ProjectE]: Found 1 Recipes of Type class com.rwtema.extrautils.crafting.ShapelessOreRecipeAlwaysLast
[17:15:13] [Server thread/INFO] [ProjectE]: Found 2 Recipes of Type class moreinventory.recipe.RecipeHolderEject
[17:15:13] [Server thread/INFO] [ProjectE]: Found 2 Recipes of Type class com.rwtema.extrautils.crafting.RecipeDifficultySpecific
[17:15:13] [Server thread/INFO] [ProjectE]: Found 7 Recipes of Type class mods.flammpfeil.slashblade.RecipeUpgradeBlade
[17:15:13] [Server thread/INFO] [ProjectE]: Found 1 Recipes of Type class com.rwtema.extrautils.crafting.RecipeUnstableIngotCrafting
[17:15:13] [Server thread/INFO] [ProjectE]: Found 24 Recipes of Type class cofh.thermalexpansion.util.crafting.RecipeStyle
[17:15:13] [Server thread/INFO] [ProjectE]: Found 1 Recipes of Type class com.rwtema.extrautils.crafting.RecipeGlove
[17:15:13] [Server thread/INFO] [ProjectE]: Found 2733 Recipes of Type class net.minecraft.item.crafting.ShapedRecipes
[17:15:13] [Server thread/INFO] [ProjectE]: Found 1 Recipes of Type class com.rwtema.extrautils.crafting.RecipeMagicalWood
[17:15:13] [Server thread/INFO] [ProjectE]: Found 1 Recipes of Type class com.rwtema.extrautils.crafting.ShapedOreRecipeAlwaysLast
[17:15:13] [Server thread/INFO] [ProjectE]: Found 1 Recipes of Type class com.rwtema.extrautils.crafting.RecipeUnstableNuggetCrafting
[17:15:13] [Server thread/INFO] [ProjectE]: Collected Mappings from moze_intel.projecte.emc.mappers.CraftingMapper
[17:15:13] [Server thread/INFO] [ProjectE]: Collected Mappings from moze_intel.projecte.emc.mappers.FluidMapper
[17:15:13] [Server thread/FATAL] [ProjectE]: Exception during Mapping Collection from Mapper moze_intel.projecte.emc.mappers.SmeltingMapper. PLEASE REPORT THIS! EMC VALUES MIGHT BE INCONSISTENT!
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: java.lang.IllegalArgumentException: outnumber has to be > 0!
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at moze_intel.projecte.emc.collector.MappingCollector.addConversion(MappingCollector.java:84)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at moze_intel.projecte.emc.collector.IntToFractionCollector.addConversion(IntToFractionCollector.java:25)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at moze_intel.projecte.emc.collector.AbstractMappingCollector.addConversion(AbstractMappingCollector.java:47)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at moze_intel.projecte.emc.mappers.SmeltingMapper.addMappings(SmeltingMapper.java:26)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at moze_intel.projecte.emc.EMCMapper.map(EMCMapper.java:98)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at moze_intel.projecte.PECore.serverStarting(PECore.java:143)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at sun.reflect.NativeMethodAccessorImpl.invoke(Unknown Source)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(Unknown Source)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at java.lang.reflect.Method.invoke(Unknown Source)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at cpw.mods.fml.common.FMLModContainer.handleModStateEvent(FMLModContainer.java:532)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at sun.reflect.GeneratedMethodAccessor3.invoke(Unknown Source)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(Unknown Source)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at java.lang.reflect.Method.invoke(Unknown Source)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at com.google.common.eventbus.EventSubscriber.handleEvent(EventSubscriber.java:74)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at com.google.common.eventbus.SynchronizedEventSubscriber.handleEvent(SynchronizedEventSubscriber.java:47)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at com.google.common.eventbus.EventBus.dispatch(EventBus.java:322)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at com.google.common.eventbus.EventBus.dispatchQueuedEvents(EventBus.java:304)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at com.google.common.eventbus.EventBus.post(EventBus.java:275)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at cpw.mods.fml.common.LoadController.sendEventToModContainer(LoadController.java:212)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at cpw.mods.fml.common.LoadController.propogateStateMessage(LoadController.java:190)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at sun.reflect.NativeMethodAccessorImpl.invoke(Unknown Source)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(Unknown Source)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at java.lang.reflect.Method.invoke(Unknown Source)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at com.google.common.eventbus.EventSubscriber.handleEvent(EventSubscriber.java:74)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at com.google.common.eventbus.SynchronizedEventSubscriber.handleEvent(SynchronizedEventSubscriber.java:47)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at com.google.common.eventbus.EventBus.dispatch(EventBus.java:322)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at com.google.common.eventbus.EventBus.dispatchQueuedEvents(EventBus.java:304)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at com.google.common.eventbus.EventBus.post(EventBus.java:275)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at cpw.mods.fml.common.LoadController.distributeStateMessage(LoadController.java:119)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at cpw.mods.fml.common.Loader.serverStarting(Loader.java:789)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at cpw.mods.fml.common.FMLCommonHandler.handleServerStarting(FMLCommonHandler.java:278)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at net.minecraft.server.integrated.IntegratedServer.func_71197_b(IntegratedServer.java:94)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at net.minecraft.server.MinecraftServer.run(MinecraftServer.java:387)
[17:15:13] [Server thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at net.minecraft.server.MinecraftServer$2.run(MinecraftServer.java:685)
[17:15:13] [Server thread/INFO] [ProjectE]: Collected Mappings from moze_intel.projecte.emc.mappers.APICustomConversionMapper
[17:15:13] [ProjectE Update Checker Server/INFO] [ProjectE]: Mod is updated.
[17:15:13] [Server thread/INFO] [ProjectE]: Mapping Collection finished
[17:15:13] [Server thread/INFO] [ProjectE]: Starting to generate Values:
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:19) => 1*minecraft:iron_ingot(265:0)" ingredient cost: 252/1 fixed value of result: 256/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE483: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE486: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE487: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE491: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE488: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE489: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE490: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE484: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE485: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] => 1*minecraft:iron_ingot(265:0)" ingredient cost: 252/1 fixed value of result: 256/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*Thaumcraft:ItemNugget(4562:0) => 1*minecraft:iron_ingot(265:0)" ingredient cost: 252/1 fixed value of result: 256/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE2903: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2897: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2898: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2904: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2900: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2902: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2901: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2905: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2899: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] => 1*minecraft:iron_ingot(265:0)" ingredient cost: 252/1 fixed value of result: 256/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE4701: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4704: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4705: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4699: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4702: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4703: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4700: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4698: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4706: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] => 1*minecraft:iron_ingot(265:0)" ingredient cost: 252/1 fixed value of result: 256/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*Thaumcraft:ItemNugget(4562:1) => 1*multidimensionalores:ingotCopper(4224:0)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 2*multidimensionalores:ingotCopper(4224:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE2862: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2864: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2863: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2865: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2868: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2869: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2861: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2866: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2867: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] => 1*multidimensionalores:ingotCopper(4224:0)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 2*multidimensionalores:ingotCopper(4224:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:31) => 1*TConstruct:materials(6774:13)" ingredient cost: 153/1 value of result: 160/1 setValueFromConversion: 0/1 + 1*OD: ingotTin + 3*OD: ingotCopper => 4*TConstruct:materials(6774:13)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:24) => 1*TConstruct:materials(6774:14)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 48*OD: ingotAluminum + 16*OD: ingotCopper => 64*TConstruct:materials(6774:14)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:20) => 1*TConstruct:materials(6774:9)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 2*TConstruct:materials(6774:9)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:21) => 1*TConstruct:materials(6774:10)" ingredient cost: 252/1 value of result: 256/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 1*TConstruct:materials(6774:10)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:22) => 1*TConstruct:materials(6774:11)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 2*TConstruct:materials(6774:11)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:29) => 1*TConstruct:materials(6774:4)" ingredient cost: 1017/1 value of result: 1024/1 setValueFromConversion: 0/1 + 4*OD: ingotIron => 1*TConstruct:materials(6774:4)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:30) => 1*TConstruct:materials(6774:5)" ingredient cost: 2043/1 value of result: 2048/1 setValueFromConversion: 0/1 + 1*OD: ingotCobalt + 1*OD: ingotArdite => 1*TConstruct:materials(6774:5)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:28) => 1*TConstruct:materials(6774:3)" ingredient cost: 1017/1 value of result: 1024/1 setValueFromConversion: 0/1 + 4*OD: ingotIron => 1*TConstruct:materials(6774:3)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:27) => 1*TConstruct:materials(6774:18)" ingredient cost: 27/1 value of result: 32/1 setValueFromConversion: 0/1 + 1*minecraft:obsidian(49:0) => 2*TConstruct:materials(6774:18)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*Thaumcraft:ItemNugget(4562:6) => 1*Thaumcraft:ItemResource(4545:2)" ingredient cost: 2043/1 fixed value of result: 2048/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:107) => 1*ThermalFoundation:material(4322:75)" ingredient cost: 702/1 value of result: 704/1 setValueFromConversion: 0/1 + 1*OD: ingotSilver + 3*OD: ingotTin + 4*OD: dustGlowstone => 4*ThermalFoundation:material(4322:75)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:106) => 1*ThermalFoundation:material(4322:74)" ingredient cost: 378/1 value of result: 384/1 setValueFromConversion: 0/1 + 1*OD: ingotSilver + 10*OD: dustRedstone + 3*OD: ingotCopper => 4*ThermalFoundation:material(4322:74)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE4743: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4748: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4749: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4750: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4746: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4747: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4751: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4744: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4745: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] => 1*ThermalFoundation:material(4322:73)" ingredient cost: 153/1 value of result: 160/1 setValueFromConversion: 0/1 + 1*OD: ingotTin + 3*OD: ingotCopper => 4*ThermalFoundation:material(4322:73)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:104) => 1*ThermalFoundation:material(4322:72)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron + 1*OD: ingotNickel => 3*ThermalFoundation:material(4322:72)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:108) => 1*ThermalFoundation:material(4322:76)" ingredient cost: 2520/1 value of result: 2521/1 setValueFromConversion: 0/1 + 4*minecraft:ender_pearl(368:0) + 1*OD: ingotSilver + 1*minecraft:blaze_powder(377:0) + 1*OD: ingotPlatinum + 1*minecraft:coal(263:1) + 1*OD: dustRedstone + 2*OD: ingotTin => 4*ThermalFoundation:material(4322:76)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE4738: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4740: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4734: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4737: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4742: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4736: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4739: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4741: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4735: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] => 1*ThermalFoundation:material(4322:67)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*ThermalFoundation:material(4322:67)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE4725: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4731: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4727: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4729: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4733: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4726: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4732: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4730: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4728: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] => 1*ThermalFoundation:material(4322:66)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*ThermalFoundation:material(4322:66)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE4717: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4716: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4720: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4721: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4718: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4723: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4724: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4719: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4722: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] => 1*ThermalFoundation:material(4322:65)" ingredient cost: 252/1 value of result: 256/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 1*ThermalFoundation:material(4322:65)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE4715: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4712: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4713: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4710: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4714: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4707: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4708: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4709: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4711: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] => 1*ThermalFoundation:material(4322:64)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 2*ThermalFoundation:material(4322:64)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:103) => 1*ThermalFoundation:material(4322:71)" ingredient cost: 1278/1 value of result: 1280/1 setValueFromConversion: 0/1 + 1*OD: ingotSilver + 1*OD: ingotGold => 2*ThermalFoundation:material(4322:71)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:101) => 1*ThermalFoundation:material(4322:69)" ingredient cost: 4095/1 value of result: 4096/1 setValueFromConversion: 0/1 + 16*OD: ingotIron => 1*ThermalFoundation:material(4322:69)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:100) => 1*ThermalFoundation:material(4322:68)" ingredient cost: 1017/1 value of result: 1024/1 setValueFromConversion: 0/1 + 4*OD: ingotIron => 1*ThermalFoundation:material(4322:68)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*Thaumcraft:ItemNugget(4562:3) => 1*multidimensionalores:ingotSilver(4230:0)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*multidimensionalores:ingotSilver(4230:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE2882: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2881: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2883: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2885: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2879: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2884: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2886: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2880: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2887: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] => 1*multidimensionalores:ingotSilver(4230:0)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*multidimensionalores:ingotSilver(4230:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*EnderIO:itemMaterial(7171:3) => 1*EnderIO:itemAlloy(7172:5)" ingredient cost: 1278/1 value of result: 1280/1 setValueFromConversion: 0/1 + 1*minecraft:ender_pearl(368:0) + 1*OD: ingotIron => 1*EnderIO:itemAlloy(7172:5)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*EnderIO:itemMaterial(7171:4) => 1*EnderIO:itemAlloy(7172:2)" ingredient cost: 3519/1 value of result: 3520/1 setValueFromConversion: 0/1 + 1*minecraft:ender_pearl(368:0) + 1*OD: ingotEnergeticAlloy => 1*EnderIO:itemAlloy(7172:2)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE503: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE504: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE501: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE502: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE509: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE508: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE506: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE505: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE507: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] => 1*Railcraft:ingot(6560:1)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 2*Railcraft:ingot(6560:1)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE516: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE517: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE511: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE512: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE510: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE514: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE513: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE518: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE515: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] => 1*Railcraft:ingot(6560:2)" ingredient cost: 252/1 value of result: 256/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 1*Railcraft:ingot(6560:2)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE522: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE524: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE526: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE519: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE521: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE525: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE527: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE520: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE523: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] => 1*Railcraft:ingot(6560:3)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*Railcraft:ingot(6560:3)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*enhancermod:item.ObsidianShard(7254:0) => 1*minecraft:obsidian(49:0)" ingredient cost: 63/1 fixed value of result: 64/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*minecraft:gold_ingot(266:0) + 8*minecraft:redstone(331:0) => 8*minecraft:glowstone_dust(348:0)" ingredient cost: 2560/1 fixed value of result: 384/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*minecraft:gold_nugget(371:0) => 1*minecraft:gold_ingot(266:0)" ingredient cost: 2043/1 value of result: 2048/1 setValueFromConversion: 0/1 + 8*OD: ingotIron => 1*minecraft:gold_ingot(266:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*Thaumcraft:ItemNugget(4562:2) => 1*multidimensionalores:ingotTin(4231:0)" ingredient cost: 252/1 value of result: 256/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 1*multidimensionalores:ingotTin(4231:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE2873: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2876: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2872: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2870: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2877: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2878: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2874: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2871: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2875: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] => 1*multidimensionalores:ingotTin(4231:0)" ingredient cost: 252/1 value of result: 256/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 1*multidimensionalores:ingotTin(4231:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*Thaumcraft:ItemNugget(4562:4) => 1*multidimensionalores:ingotLead(4225:0)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*multidimensionalores:ingotLead(4225:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE2888: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2891: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2894: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2892: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2889: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2893: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2896: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2890: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2895: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] => 1*multidimensionalores:ingotLead(4225:0)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*multidimensionalores:ingotLead(4225:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:19) => 1*minecraft:iron_ingot(265:0)" ingredient cost: 252/1 fixed value of result: 256/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE483: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE486: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE487: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE491: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE488: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE489: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE490: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE484: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE485: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] => 1*minecraft:iron_ingot(265:0)" ingredient cost: 252/1 fixed value of result: 256/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*Thaumcraft:ItemNugget(4562:0) => 1*minecraft:iron_ingot(265:0)" ingredient cost: 252/1 fixed value of result: 256/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE2903: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2897: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2898: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2904: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2900: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2902: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2901: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2905: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2899: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] => 1*minecraft:iron_ingot(265:0)" ingredient cost: 252/1 fixed value of result: 256/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE4701: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4704: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4705: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4699: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4702: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4703: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4700: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4698: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4706: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] => 1*minecraft:iron_ingot(265:0)" ingredient cost: 252/1 fixed value of result: 256/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*Thaumcraft:ItemNugget(4562:1) => 1*multidimensionalores:ingotCopper(4224:0)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 2*multidimensionalores:ingotCopper(4224:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE2862: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2864: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2863: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2865: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2868: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2869: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2861: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2866: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2867: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] => 1*multidimensionalores:ingotCopper(4224:0)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 2*multidimensionalores:ingotCopper(4224:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:31) => 1*TConstruct:materials(6774:13)" ingredient cost: 153/1 value of result: 160/1 setValueFromConversion: 0/1 + 1*OD: ingotTin + 3*OD: ingotCopper => 4*TConstruct:materials(6774:13)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:24) => 1*TConstruct:materials(6774:14)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 48*OD: ingotAluminum + 16*OD: ingotCopper => 64*TConstruct:materials(6774:14)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:20) => 1*TConstruct:materials(6774:9)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 2*TConstruct:materials(6774:9)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:21) => 1*TConstruct:materials(6774:10)" ingredient cost: 252/1 value of result: 256/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 1*TConstruct:materials(6774:10)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:22) => 1*TConstruct:materials(6774:11)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 2*TConstruct:materials(6774:11)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:29) => 1*TConstruct:materials(6774:4)" ingredient cost: 1017/1 value of result: 1024/1 setValueFromConversion: 0/1 + 4*OD: ingotIron => 1*TConstruct:materials(6774:4)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:30) => 1*TConstruct:materials(6774:5)" ingredient cost: 2043/1 value of result: 2048/1 setValueFromConversion: 0/1 + 1*OD: ingotCobalt + 1*OD: ingotArdite => 1*TConstruct:materials(6774:5)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:28) => 1*TConstruct:materials(6774:3)" ingredient cost: 1017/1 value of result: 1024/1 setValueFromConversion: 0/1 + 4*OD: ingotIron => 1*TConstruct:materials(6774:3)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:27) => 1*TConstruct:materials(6774:18)" ingredient cost: 27/1 value of result: 32/1 setValueFromConversion: 0/1 + 1*minecraft:obsidian(49:0) => 2*TConstruct:materials(6774:18)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*Thaumcraft:ItemNugget(4562:6) => 1*Thaumcraft:ItemResource(4545:2)" ingredient cost: 2043/1 fixed value of result: 2048/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:107) => 1*ThermalFoundation:material(4322:75)" ingredient cost: 702/1 value of result: 704/1 setValueFromConversion: 0/1 + 1*OD: ingotSilver + 3*OD: ingotTin + 4*OD: dustGlowstone => 4*ThermalFoundation:material(4322:75)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:106) => 1*ThermalFoundation:material(4322:74)" ingredient cost: 378/1 value of result: 384/1 setValueFromConversion: 0/1 + 1*OD: ingotSilver + 10*OD: dustRedstone + 3*OD: ingotCopper => 4*ThermalFoundation:material(4322:74)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE4743: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4748: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4749: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4750: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4746: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4747: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4751: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4744: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4745: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] => 1*ThermalFoundation:material(4322:73)" ingredient cost: 153/1 value of result: 160/1 setValueFromConversion: 0/1 + 1*OD: ingotTin + 3*OD: ingotCopper => 4*ThermalFoundation:material(4322:73)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:104) => 1*ThermalFoundation:material(4322:72)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron + 1*OD: ingotNickel => 3*ThermalFoundation:material(4322:72)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:108) => 1*ThermalFoundation:material(4322:76)" ingredient cost: 2520/1 value of result: 2521/1 setValueFromConversion: 0/1 + 4*minecraft:ender_pearl(368:0) + 1*OD: ingotSilver + 1*minecraft:blaze_powder(377:0) + 1*OD: ingotPlatinum + 1*minecraft:coal(263:1) + 1*OD: dustRedstone + 2*OD: ingotTin => 4*ThermalFoundation:material(4322:76)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE4738: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4740: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4734: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4737: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4742: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4736: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4739: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4741: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4735: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] => 1*ThermalFoundation:material(4322:67)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*ThermalFoundation:material(4322:67)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE4725: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4731: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4727: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4729: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4733: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4726: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4732: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4730: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4728: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] => 1*ThermalFoundation:material(4322:66)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*ThermalFoundation:material(4322:66)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE4717: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4716: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4720: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4721: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4718: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4723: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4724: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4719: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4722: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] => 1*ThermalFoundation:material(4322:65)" ingredient cost: 252/1 value of result: 256/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 1*ThermalFoundation:material(4322:65)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE4715: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4712: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4713: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4710: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4714: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4707: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4708: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4709: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4711: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] => 1*ThermalFoundation:material(4322:64)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 2*ThermalFoundation:material(4322:64)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:103) => 1*ThermalFoundation:material(4322:71)" ingredient cost: 1278/1 value of result: 1280/1 setValueFromConversion: 0/1 + 1*OD: ingotSilver + 1*OD: ingotGold => 2*ThermalFoundation:material(4322:71)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:101) => 1*ThermalFoundation:material(4322:69)" ingredient cost: 4095/1 value of result: 4096/1 setValueFromConversion: 0/1 + 16*OD: ingotIron => 1*ThermalFoundation:material(4322:69)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:100) => 1*ThermalFoundation:material(4322:68)" ingredient cost: 1017/1 value of result: 1024/1 setValueFromConversion: 0/1 + 4*OD: ingotIron => 1*ThermalFoundation:material(4322:68)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*Thaumcraft:ItemNugget(4562:3) => 1*multidimensionalores:ingotSilver(4230:0)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*multidimensionalores:ingotSilver(4230:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE2882: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2881: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2883: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2885: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2879: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2884: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2886: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2880: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2887: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] => 1*multidimensionalores:ingotSilver(4230:0)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*multidimensionalores:ingotSilver(4230:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*EnderIO:itemMaterial(7171:3) => 1*EnderIO:itemAlloy(7172:5)" ingredient cost: 1278/1 value of result: 1280/1 setValueFromConversion: 0/1 + 1*minecraft:ender_pearl(368:0) + 1*OD: ingotIron => 1*EnderIO:itemAlloy(7172:5)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*EnderIO:itemMaterial(7171:4) => 1*EnderIO:itemAlloy(7172:2)" ingredient cost: 3519/1 value of result: 3520/1 setValueFromConversion: 0/1 + 1*minecraft:ender_pearl(368:0) + 1*OD: ingotEnergeticAlloy => 1*EnderIO:itemAlloy(7172:2)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE503: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE504: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE501: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE502: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE509: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE508: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE506: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE505: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE507: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] => 1*Railcraft:ingot(6560:1)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 2*Railcraft:ingot(6560:1)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE516: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE517: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE511: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE512: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE510: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE514: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE513: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE518: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE515: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] => 1*Railcraft:ingot(6560:2)" ingredient cost: 252/1 value of result: 256/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 1*Railcraft:ingot(6560:2)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE522: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE524: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE526: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE519: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE521: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE525: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE527: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE520: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE523: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] => 1*Railcraft:ingot(6560:3)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*Railcraft:ingot(6560:3)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*enhancermod:item.ObsidianShard(7254:0) => 1*minecraft:obsidian(49:0)" ingredient cost: 63/1 fixed value of result: 64/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*minecraft:gold_ingot(266:0) + 8*minecraft:redstone(331:0) => 8*minecraft:glowstone_dust(348:0)" ingredient cost: 2560/1 fixed value of result: 384/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*minecraft:gold_nugget(371:0) => 1*minecraft:gold_ingot(266:0)" ingredient cost: 2043/1 value of result: 2048/1 setValueFromConversion: 0/1 + 8*OD: ingotIron => 1*minecraft:gold_ingot(266:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*Thaumcraft:ItemNugget(4562:2) => 1*multidimensionalores:ingotTin(4231:0)" ingredient cost: 252/1 value of result: 256/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 1*multidimensionalores:ingotTin(4231:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE2873: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2876: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2872: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2870: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2877: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2878: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2874: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2871: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2875: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] => 1*multidimensionalores:ingotTin(4231:0)" ingredient cost: 252/1 value of result: 256/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 1*multidimensionalores:ingotTin(4231:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*Thaumcraft:ItemNugget(4562:4) => 1*multidimensionalores:ingotLead(4225:0)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*multidimensionalores:ingotLead(4225:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE2888: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2891: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2894: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2892: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2889: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2893: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2896: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2890: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2895: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] => 1*multidimensionalores:ingotLead(4225:0)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*multidimensionalores:ingotLead(4225:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:19) => 1*minecraft:iron_ingot(265:0)" ingredient cost: 252/1 fixed value of result: 256/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE483: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE486: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE487: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE491: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE488: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE489: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE490: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE484: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE485: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] => 1*minecraft:iron_ingot(265:0)" ingredient cost: 252/1 fixed value of result: 256/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*Thaumcraft:ItemNugget(4562:0) => 1*minecraft:iron_ingot(265:0)" ingredient cost: 252/1 fixed value of result: 256/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE2903: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2897: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2898: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2904: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2900: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2902: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2901: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2905: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE2899: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] => 1*minecraft:iron_ingot(265:0)" ingredient cost: 252/1 fixed value of result: 256/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE4701: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4704: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4705: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4699: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4702: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4703: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4700: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4698: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] + 1*NSSFAKE4706: [1xitem.thermalfoundation.material@8, 1xitem.ItemNugget@0, 1xitem.railcraft.nugget@0, 1xitem.oreberry@0, 1xitem.tconstruct.Materials@19, 1xitem.beeNugget@0] => 1*minecraft:iron_ingot(265:0)" ingredient cost: 252/1 fixed value of result: 256/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*Thaumcraft:ItemNugget(4562:1) => 1*multidimensionalores:ingotCopper(4224:0)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 2*multidimensionalores:ingotCopper(4224:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE2862: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2864: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2863: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2865: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2868: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2869: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2861: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2866: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE2867: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] => 1*multidimensionalores:ingotCopper(4224:0)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 2*multidimensionalores:ingotCopper(4224:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:31) => 1*TConstruct:materials(6774:13)" ingredient cost: 153/1 value of result: 160/1 setValueFromConversion: 0/1 + 1*OD: ingotTin + 3*OD: ingotCopper => 4*TConstruct:materials(6774:13)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:24) => 1*TConstruct:materials(6774:14)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 48*OD: ingotAluminum + 16*OD: ingotCopper => 64*TConstruct:materials(6774:14)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:20) => 1*TConstruct:materials(6774:9)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 2*TConstruct:materials(6774:9)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:21) => 1*TConstruct:materials(6774:10)" ingredient cost: 252/1 value of result: 256/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 1*TConstruct:materials(6774:10)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:22) => 1*TConstruct:materials(6774:11)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 2*TConstruct:materials(6774:11)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:29) => 1*TConstruct:materials(6774:4)" ingredient cost: 1017/1 value of result: 1024/1 setValueFromConversion: 0/1 + 4*OD: ingotIron => 1*TConstruct:materials(6774:4)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:30) => 1*TConstruct:materials(6774:5)" ingredient cost: 2043/1 value of result: 2048/1 setValueFromConversion: 0/1 + 1*OD: ingotCobalt + 1*OD: ingotArdite => 1*TConstruct:materials(6774:5)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:28) => 1*TConstruct:materials(6774:3)" ingredient cost: 1017/1 value of result: 1024/1 setValueFromConversion: 0/1 + 4*OD: ingotIron => 1*TConstruct:materials(6774:3)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*TConstruct:materials(6774:27) => 1*TConstruct:materials(6774:18)" ingredient cost: 27/1 value of result: 32/1 setValueFromConversion: 0/1 + 1*minecraft:obsidian(49:0) => 2*TConstruct:materials(6774:18)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*Thaumcraft:ItemNugget(4562:6) => 1*Thaumcraft:ItemResource(4545:2)" ingredient cost: 2043/1 fixed value of result: 2048/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:107) => 1*ThermalFoundation:material(4322:75)" ingredient cost: 702/1 value of result: 704/1 setValueFromConversion: 0/1 + 1*OD: ingotSilver + 3*OD: ingotTin + 4*OD: dustGlowstone => 4*ThermalFoundation:material(4322:75)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:106) => 1*ThermalFoundation:material(4322:74)" ingredient cost: 378/1 value of result: 384/1 setValueFromConversion: 0/1 + 1*OD: ingotSilver + 10*OD: dustRedstone + 3*OD: ingotCopper => 4*ThermalFoundation:material(4322:74)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE4743: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4748: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4749: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4750: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4746: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4747: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4751: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4744: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] + 1*NSSFAKE4745: [1xitem.thermalfoundation.material@105, 1xitem.tconstruct.Materials@31] => 1*ThermalFoundation:material(4322:73)" ingredient cost: 153/1 value of result: 160/1 setValueFromConversion: 0/1 + 1*OD: ingotTin + 3*OD: ingotCopper => 4*ThermalFoundation:material(4322:73)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:104) => 1*ThermalFoundation:material(4322:72)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron + 1*OD: ingotNickel => 3*ThermalFoundation:material(4322:72)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:108) => 1*ThermalFoundation:material(4322:76)" ingredient cost: 2520/1 value of result: 2521/1 setValueFromConversion: 0/1 + 4*minecraft:ender_pearl(368:0) + 1*OD: ingotSilver + 1*minecraft:blaze_powder(377:0) + 1*OD: ingotPlatinum + 1*minecraft:coal(263:1) + 1*OD: dustRedstone + 2*OD: ingotTin => 4*ThermalFoundation:material(4322:76)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE4738: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4740: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4734: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4737: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4742: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4736: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4739: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4741: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE4735: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] => 1*ThermalFoundation:material(4322:67)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*ThermalFoundation:material(4322:67)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE4725: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4731: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4727: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4729: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4733: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4726: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4732: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4730: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE4728: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] => 1*ThermalFoundation:material(4322:66)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*ThermalFoundation:material(4322:66)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE4717: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4716: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4720: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4721: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4718: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4723: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4724: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4719: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE4722: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] => 1*ThermalFoundation:material(4322:65)" ingredient cost: 252/1 value of result: 256/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 1*ThermalFoundation:material(4322:65)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE4715: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4712: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4713: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4710: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4714: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4707: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4708: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4709: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE4711: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] => 1*ThermalFoundation:material(4322:64)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 2*ThermalFoundation:material(4322:64)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:103) => 1*ThermalFoundation:material(4322:71)" ingredient cost: 1278/1 value of result: 1280/1 setValueFromConversion: 0/1 + 1*OD: ingotSilver + 1*OD: ingotGold => 2*ThermalFoundation:material(4322:71)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:101) => 1*ThermalFoundation:material(4322:69)" ingredient cost: 4095/1 value of result: 4096/1 setValueFromConversion: 0/1 + 16*OD: ingotIron => 1*ThermalFoundation:material(4322:69)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*ThermalFoundation:material(4322:100) => 1*ThermalFoundation:material(4322:68)" ingredient cost: 1017/1 value of result: 1024/1 setValueFromConversion: 0/1 + 4*OD: ingotIron => 1*ThermalFoundation:material(4322:68)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*Thaumcraft:ItemNugget(4562:3) => 1*multidimensionalores:ingotSilver(4230:0)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*multidimensionalores:ingotSilver(4230:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE2882: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2881: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2883: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2885: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2879: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2884: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2886: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2880: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] + 1*NSSFAKE2887: [1xitem.thermalfoundation.material@98, 1xitem.ItemNugget@3, 1xitem.beeNugget@3] => 1*multidimensionalores:ingotSilver(4230:0)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*multidimensionalores:ingotSilver(4230:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*EnderIO:itemMaterial(7171:3) => 1*EnderIO:itemAlloy(7172:5)" ingredient cost: 1278/1 value of result: 1280/1 setValueFromConversion: 0/1 + 1*minecraft:ender_pearl(368:0) + 1*OD: ingotIron => 1*EnderIO:itemAlloy(7172:5)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*EnderIO:itemMaterial(7171:4) => 1*EnderIO:itemAlloy(7172:2)" ingredient cost: 3519/1 value of result: 3520/1 setValueFromConversion: 0/1 + 1*minecraft:ender_pearl(368:0) + 1*OD: ingotEnergeticAlloy => 1*EnderIO:itemAlloy(7172:2)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE503: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE504: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE501: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE502: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE509: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE508: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE506: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE505: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] + 1*NSSFAKE507: [1xitem.thermalfoundation.material@96, 1xitem.ItemNugget@1, 1xitem.railcraft.nugget@2, 1xitem.oreberry@2, 1xitem.tconstruct.Materials@20, 1xitem.beeNugget@1] => 1*Railcraft:ingot(6560:1)" ingredient cost: 126/1 value of result: 128/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 2*Railcraft:ingot(6560:1)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE516: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE517: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE511: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE512: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE510: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE514: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE513: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE518: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE515: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] => 1*Railcraft:ingot(6560:2)" ingredient cost: 252/1 value of result: 256/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 1*Railcraft:ingot(6560:2)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE522: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE524: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE526: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE519: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE521: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE525: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE527: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE520: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE523: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] => 1*Railcraft:ingot(6560:3)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*Railcraft:ingot(6560:3)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*enhancermod:item.ObsidianShard(7254:0) => 1*minecraft:obsidian(49:0)" ingredient cost: 63/1 fixed value of result: 64/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*minecraft:gold_ingot(266:0) + 8*minecraft:redstone(331:0) => 8*minecraft:glowstone_dust(348:0)" ingredient cost: 2560/1 fixed value of result: 384/1
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*minecraft:gold_nugget(371:0) => 1*minecraft:gold_ingot(266:0)" ingredient cost: 2043/1 value of result: 2048/1 setValueFromConversion: 0/1 + 8*OD: ingotIron => 1*minecraft:gold_ingot(266:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*Thaumcraft:ItemNugget(4562:2) => 1*multidimensionalores:ingotTin(4231:0)" ingredient cost: 252/1 value of result: 256/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 1*multidimensionalores:ingotTin(4231:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE2873: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2876: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2872: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2870: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2877: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2878: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2874: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2871: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] + 1*NSSFAKE2875: [1xitem.thermalfoundation.material@97, 1xitem.ItemNugget@2, 1xitem.railcraft.nugget@3, 1xitem.oreberry@3, 1xitem.tconstruct.Materials@21, 1xitem.beeNugget@2] => 1*multidimensionalores:ingotTin(4231:0)" ingredient cost: 252/1 value of result: 256/1 setValueFromConversion: 0/1 + 1*OD: ingotIron => 1*multidimensionalores:ingotTin(4231:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 9*Thaumcraft:ItemNugget(4562:4) => 1*multidimensionalores:ingotLead(4225:0)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*multidimensionalores:ingotLead(4225:0)
[17:15:13] [Server thread/WARN] [ProjectE]: EMC Exploit: "0/1 + 1*NSSFAKE2888: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2891: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2894: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2892: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2889: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2893: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2896: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2890: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] + 1*NSSFAKE2895: [1xitem.thermalfoundation.material@99, 1xitem.ItemNugget@4, 1xitem.railcraft.nugget@4, 1xitem.beeNugget@4] => 1*multidimensionalores:ingotLead(4225:0)" ingredient cost: 504/1 value of result: 512/1 setValueFromConversion: 0/1 + 2*OD: ingotIron => 1*multidimensionalores:ingotLead(4225:0)
[17:15:13] [Server thread/INFO] [ProjectE]: Generated Values...
[17:15:14] [Server thread/INFO] [ProjectE]: Registered 3918 EMC values. (took 1069 ms)
[17:15:15] [Server thread/INFO] [STDOUT]: [ruby.bamboo.entity.EntityBambooSpear:<clinit>:58]: LMM??知???????
[17:15:15] [Server thread/WARN] [factorization]: Aborting attempt to spawn DSE in Hammerspace
[17:15:15] [Server thread/INFO] [STDOUT]: [CoroUtil.forge.CoroAI:initTry:91]: CoroUtil being reinitialized
[17:15:16] [Server thread/INFO] [FML]: InvTweaks: net.minecraft.inventory.ContainerChest
[17:15:16] [Server thread/INFO] [FML]: InvTweaks: net.minecraft.inventory.ContainerHopper
[17:15:16] [Server thread/INFO] [FML]: InvTweaks: net.minecraft.inventory.ContainerRepair
[17:15:16] [Server thread/INFO] [EnderCore]: Transforming Class [net.minecraft.inventory.ContainerRepair], Method [func_82848_d]
[17:15:16] [Server thread/INFO] [EnderCore]: Transforming net.minecraft.inventory.ContainerRepair Finished.
[17:15:16] [Server thread/INFO] [FML]: InvTweaks: net.minecraft.inventory.ContainerDispenser
[17:15:16] [Server thread/INFO] [FML]: InvTweaks: net.minecraft.inventory.ContainerBrewingStand
[17:15:16] [Server thread/INFO] [FML]: InvTweaks: net.minecraft.inventory.ContainerBeacon
[17:15:16] [Server thread/INFO] [FML]: InvTweaks: net.minecraft.inventory.ContainerMerchant
[17:15:16] [Server thread/INFO]: Changing view distance to 9, from 10
[17:15:16] [Netty Client IO #0/INFO] [FML]: Server protocol version 2
[17:15:16] [Netty IO #1/INFO] [FML]: Client protocol version 2
[17:15:16] [Netty IO #1/INFO] [FML]: Client attempting to join with 140 mods : BuildCraft|Silicon@7.1.17,ForgeMicroblock@1.2.0.345,MoreEnchants@1.3.0,MagicBees@2.4.3,dualhotbar@1.3,ProjRed|Integration@4.7.0pre12.95,CoroAI@v1.0,endercore@1.7.10-0.2.0.36_beta,bspkrsCore@6.12,craftguide@1.6.8.1,dendrology@1.7.10-1.3.1,BuildCraft|Robotics@7.1.17,factorization.misc@0.8.100,MoreInventoryMod@2.2.9,MutantCreatures@1.4.8,bookshelf@1.0.4.187,technom@0.12.4,McMultipart@1.2.0.345,lootablebodies@1.3.2,betterbuilderswands@0.6.0,ExtendedRenderer@v1.0,ProjRed|Fabrication@4.7.0pre12.95,ExtraUtilities@1.2.12,Railcraft@9.12.2.0,multidimensionalores@a1,technomCore@0.12.4,levelup@0.6,ThermalFoundation@1.7.10R1.2.5,ForgeMultipart@1.2.0.345,ConfigMod@v1.0,RedstoneArsenal@1.7.10R1.1.2,ProjectE@1.7.10-PE1.10.0,MCFrames@1.0,koresample@1.7.10-1.2.5,BuildMod@v1.0,CoFHCore@1.7.10R3.1.3,MapWriter@2.1.2,fz.scrap@0.8.100,FastCraft@1.21,Forge@10.13.4.1614,bn@1.0,ThaumicTinkerer@unspecified,EnderTanks@rev16-beta1,BuildCraft|Energy@7.1.17,AdvancedSolarPanel@1.7.10-3.5.1,IC2@2.2.815-experimental,JABBA@1.2.2,ShetiPhianCore@3.0.0,arsmagica2@1.4.0.009,FML@7.10.99.99,enderutilities@0.5.3,worldedit@6.0-beta-01,factorization@0.8.100,<CoFH ASM>@000,Neat@GRADLE:VERSION-GRADLE:BUILD,aimbow-mod@0.1.0,WailaHarvestability@1.1.6,ThermalDynamics@1.7.10R1.2.0,ProjRed|Illumination@4.7.0pre12.95,enhancermod@1.8.6,plantmegapack@4.33,shipwrecks_winslow@1.6.2,MiniBosses@v1.1.2,Botania@r1.8-249,levels@r2.3.0,NotEnoughItems@1.0.5.120,Thaumcraft@4.2.3.5,ism@1.4.2 MC-1.7.10,Waila@1.5.10,ProjRed|Compatibility@4.7.0pre12.95,ForgeRelocation@0.0.1.4,TConstruct@1.7.10-1.8.8.build988,factorization.dimensionalSlice@0.8.100,simplyjetpacks@1.5.3,StatusEffectHUD@1.26,StevesFactoryManager@A93,appliedenergistics2-core@rv3-beta-6,factorization.notify@1.0,horn_plenty@1.0.0,BuildCraft|Core@7.1.17,AM2-Preloader@0.0.3,factorization.truth@0.8.100,TF2Dispenser@1.7.10,ParticleMan@v1.0,wawla@1.3.1,RelocationFMP@0.0.1.2,mcp@9.05,ForgottenNature@1.6.7,Mantle@1.7.10-0.3.2.jenkins191,ProjRed|Transmission@4.7.0pre12.95,TF2Sentry@1.7.10,appliedenergistics2@rv3-beta-6,TF2Teleporter@1.7.10,gokiStats@1.0.0,MobiusCore@1.2.5,jewelrycraft2@1.0.11,inventorytweaks@1.58-147-645ca10,ThermalExpansion@1.7.10R4.1.4,millenaire@6.0.0,BuildCraft|Factory@7.1.17,GraviSuite@1.7.10-2.0.3,TF2TeamAddon@1.7.10,EnderStorage@1.4.7.37,Additional-Buildcraft-Objects@MC1.7.10-BC7.1release4.0.9,dungeonpack@1.7.10-1.0,flammpfeil.slashblade@mc1.7.10-r41,eplus@3.0.2-d,MemoryCleaner@1.0,EnderIO@1.7.10-2.3.0.429_beta,InfernalMobs@1.5.4,UnicodeFontFixer@1.1.9-mc1.7.10,BambooMod@Minecraft1.7.10 var2.6.8.3,AWWayofTime@v1.3.3,MrTJPCoreMod@1.1.0.33,IronChest@6.0.62.742,Opis@1.2.5,CodeChickenCore@1.0.7.47,cuchaz.powerTools@1.7.10-1.3,AnimationAPI@1.2.4,hearts@1.0,EnhancedInventories@1.7.10-1.0.13,ThaumicTinkerer-preloader@0.1,DamageIndicatorsMod@3.2.0,bambootransformer@1.0.0,SpecialArmor@1.7.10,InputFix@1.7.x-v2,debug@1.0,BuildCraft|Transport@7.1.17,da3dsoulASMFix@0.1.0,Baubles@1.0.1.10,recipehandler@1.7.10,ProjRed|Core@4.7.0pre12.95,denseores@1.0,ThaumcraftMobAspects@1.7.2-2A,ProjRed|Exploration@4.7.0pre12.95,hud@1.1a,Forestry@4.2.15.63,BuildCraft|Builders@7.1.17,mobends@0.20.1,zyinhud@1.3.9
[17:15:16] [Netty IO #1/INFO] [FML]: Attempting connection with missing mods [] at CLIENT
[17:15:16] [Netty Client IO #0/INFO] [FML]: Attempting connection with missing mods [] at SERVER
[17:15:16] [Server thread/INFO] [da3dsoulASMFix]: Transforming Class: net/minecraft/pathfinding/PathFinder
[17:15:16] [Server thread/INFO] [da3dsoulASMFix]: Transformed Method: func_82565_a
[17:15:16] [Server thread/INFO] [da3dsoulASMFix]: Transformed Method: func_82565_a
[17:15:16] [Client thread/INFO] [FML]: [Client thread] Client side modded connection established
[17:15:16] [Client thread/INFO]: [CHAT] A new §aMoreInventoryMod§r version is available : §e2.3.0
[17:15:16] [Server thread/INFO] [FML]: [Server thread] Server side modded connection established
[17:15:16] [Server thread/INFO]: 777[local:E:e490e7e3] logged in with entity id 617 at (156.03484182448105, 90.0, 98.30089074489997)
[17:15:16] [Server thread/INFO]: 777 加入了游?
[17:15:17] [Client thread/INFO] [LiteLoader]: Forge ClientCommandHandler was found, outbound commands will be processed by Forge
[17:15:17] [Client thread/INFO] [ThermalExpansion]: Receiving Server Configuration...
[17:15:17] [Client thread/INFO] [THAUMCRAFT]: Client received server config settings.
[17:15:17] [Client thread/INFO] [THAUMCRAFT]: CHEAT_SHEET[false], WARDED_STONE[true], MIRRORS[true], HARD_NODES[true], WUSS_MODE[false], RESEARCH_DIFFICULTY[0], ASPECT_TOTAL_CAP[100
[SMC INF]OpenGL Version : 4.5.0 NVIDIA 368.22
[SMC INF]Vendor :  NVIDIA Corporation
[SMC INF]Renderer : GeForce GTX 960/PCIe/SSE2
[SMC INF]Capabilities  2.0  2.1  3.0  3.2  4.0
[SMC INF]GL_MAX_DRAW_BUFFERS = 8
[SMC INF]GL_MAX_COLOR_ATTACHMENTS_EXT = 8
[SMC INF]GL_MAX_TEXTURE_IMAGE_UNITS = 32
[SMC INF]Framebuffer created.
[SMC INF]Reset model renderers
[SMC INF]Reset world renderers
[SMC INF].
[17:15:18] [Client thread/WARN] [FML]: =============================================================
[17:15:18] [Client thread/WARN] [FML]: MOD HAS DIRECT REFERENCE System.exit() THIS IS NOT ALLOWED REROUTING TO FML!
[17:15:18] [Client thread/WARN] [FML]: Offendor: truetyper/TrueTypeFont.loadImage(Ljava/awt/image/BufferedImage;)I
[17:15:18] [Client thread/WARN] [FML]: Use FMLCommonHandler.exitJava instead
[17:15:18] [Client thread/WARN] [FML]: =============================================================
[17:15:18] [Server thread/INFO] [ProjectE]: Sent EMC data packets to: 777
[17:15:18] [Server thread/INFO] [EnderCore]: Sending server configs to client for com.enderio.core.common.config.ConfigHandler
[17:15:18] [Server thread/INFO] [Waila]: Player EntityPlayerMP['777'/617, l='新的世界', x=156.03, y=90.00, z=98.30] connected. Sending ping
[17:15:18] [Client thread/INFO] [STDOUT]: [truetyper.TrueTypeFont:<init>:94]: TrueTypeFont loaded: java.awt.Font[family=Arial,name=Arial,style=plain,size=12] - AntiAlias = true
[17:15:18] [Client thread/INFO]: [CHAT] Damage Indicators was unable to check for updates!
[17:15:18] [Client thread/INFO] [MapWriter]: Mw.load: loading...
[17:15:19] [Client thread/INFO] [MapWriter]: generating block colours
[17:15:19] [Client thread/INFO] [MapWriter]: loading block colour overrides file C:\Users\Chiba\AppData\Roaming\.minecraft\config\MapWriterBlockColourOverrides.txt
[17:15:19] [Client thread/INFO] [MapWriter]: generating block map colours from textures
[17:15:19] [Client thread/INFO] [MapWriter]: created new MwTexture from GL texture id 22 (2048x2048) (4194304 pixels)
[17:15:19] [Client thread/INFO] [MapWriter]: processed 6017 block textures, 24408 skipped, 484 exceptions
[17:15:19] [Client thread/INFO] [MapWriter]: loading block colour overrides file C:\Users\Chiba\AppData\Roaming\.minecraft\config\MapWriterBlockColourOverrides.txt
[17:15:19] [Client thread/INFO] [MapWriter]: saving block colours to 'C:\Users\Chiba\AppData\Roaming\.minecraft\config\MapWriterBlockColours.txt'
[17:15:19] [Server thread/WARN]: Can't keep up! Did the system time change, or is the server overloaded? Running 3662ms behind, skipping 73 tick(s)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:47]: ==== N ====
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:48]:  at (724, 372)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:50]:     |0.5, 0.0, 0.0, 0.0|
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:50]:     |0.0, 0.5, 0.0, 0.0|
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:50]:     |0.0, 0.0, 1.0, 0.0|
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:50]:     |-7.076547, -31.207731, -2000.0, 1.0|
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[0] = unicodefontfixer.FontRendererEx.drawStringChecked(FontRendererEx.java:62)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[1] = unicodefontfixer.FontRendererEx.func_78261_a(FontRendererEx.java:108)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[2] = com.thevoxelbox.voxelmap.d.a(Unknown Source)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[3] = com.thevoxelbox.voxelmap.d.b(Unknown Source)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[4] = com.thevoxelbox.voxelmap.d.a(Unknown Source)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[5] = com.thevoxelbox.voxelmap.l.a(Unknown Source)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[6] = com.thevoxelbox.voxelmap.litemod.LiteModVoxelMap.onPostRenderHUD(Unknown Source)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[7] = com.mumfrey.liteloader.client.ClientEvents.postRenderHUD(ClientEvents.java:608)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[8] = com.mumfrey.liteloader.client.CallbackProxyClient.postRenderHUDandGUI(CallbackProxyClient.java:201)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[9] = net.minecraft.client.renderer.EntityRenderer.func_78480_b(EntityRenderer.java:1041)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[10] = net.minecraft.client.Minecraft.func_71411_J(Minecraft.java:1001)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[11] = net.minecraft.client.Minecraft.func_99999_d(Minecraft.java:898)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[12] = net.minecraft.client.main.Main.main(SourceFile:148)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[13] = sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[14] = sun.reflect.NativeMethodAccessorImpl.invoke(Unknown Source)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[15] = sun.reflect.DelegatingMethodAccessorImpl.invoke(Unknown Source)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[16] = java.lang.reflect.Method.invoke(Unknown Source)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[17] = net.minecraft.launchwrapper.Launch.launch(Launch.java:135)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[18] = net.minecraft.launchwrapper.Launch.main(Launch.java:28)
[17:15:21] [Client thread/INFO]: [CHAT] §b[MACROS] Using config §aDefault Configuration
[17:15:21] [Client thread/INFO] [LiteLoader]: Forge ClientCommandHandler was found, outbound commands will be processed by Forge
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:47]: ==== S ====
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:48]:  at (-2, 0)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:50]:     |0.1953125, 0.0, 0.0, 0.0|
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:50]:     |0.0, 0.1953125, 0.0, 0.0|
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:50]:     |0.0, 0.0, 1.0, 0.0|
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:50]:     |422.0, 20.0, -2000.0, 1.0|
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[0] = unicodefontfixer.FontRendererEx.drawStringChecked(FontRendererEx.java:62)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[1] = unicodefontfixer.FontRendererEx.func_78261_a(FontRendererEx.java:108)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[2] = net.minecraft.client.gui.Gui.func_73732_a(SourceFile:95)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[3] = tk.nukeduck.hud.element.ExtraGuiElementCompass.render(ExtraGuiElementCompass.java:74)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[4] = tk.nukeduck.hud.BetterHud.onRenderTick(BetterHud.java:193)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[5] = cpw.mods.fml.common.eventhandler.ASMEventHandler_971_BetterHud_onRenderTick_Post.invoke(.dynamic)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[6] = cpw.mods.fml.common.eventhandler.ASMEventHandler.invoke(ASMEventHandler.java:54)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[7] = cpw.mods.fml.common.eventhandler.EventBus.post(EventBus.java:140)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[8] = net.minecraftforge.client.GuiIngameForge.post(GuiIngameForge.java:899)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[9] = net.minecraftforge.client.GuiIngameForge.func_73830_a(GuiIngameForge.java:176)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[10] = net.minecraft.client.renderer.EntityRenderer.func_78480_b(EntityRenderer.java:1038)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[11] = net.minecraft.client.Minecraft.func_71411_J(Minecraft.java:1001)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[12] = net.minecraft.client.Minecraft.func_99999_d(Minecraft.java:898)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[13] = net.minecraft.client.main.Main.main(SourceFile:148)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[14] = sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[15] = sun.reflect.NativeMethodAccessorImpl.invoke(Unknown Source)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[16] = sun.reflect.DelegatingMethodAccessorImpl.invoke(Unknown Source)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[17] = java.lang.reflect.Method.invoke(Unknown Source)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[18] = net.minecraft.launchwrapper.Launch.launch(Launch.java:135)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[19] = net.minecraft.launchwrapper.Launch.main(Launch.java:28)
[17:15:21] [Client thread/INFO]: [CHAT] InvTweaks: 配置文件已?入
[17:15:21] [Client thread/INFO] [inventorytweaks]: net.minecraft.client.gui.GuiIngameMenu
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:47]: ==== home (425m) ====
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:48]:  at (-20, 0)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:50]:     |0.31388, 4.6771764E-9, -1.8708706E-8, -0.0|
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:50]:     |5.5187925E-9, -0.31388, 4.6771764E-9, -0.0|
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:50]:     |-2.2725368E-8, 0.0, -0.31388003, 0.0|
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:50]:     |-4.3655357, -36.656364, 104.96761, 1.0|
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[0] = unicodefontfixer.FontRendererEx.drawStringChecked(FontRendererEx.java:62)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[1] = unicodefontfixer.FontRendererEx.func_78276_b(FontRendererEx.java:103)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[2] = com.thevoxelbox.voxelmap.c.z.func_76986_a(Unknown Source)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[3] = net.minecraft.client.renderer.entity.RenderManager.func_147939_a(RenderManager.java:293)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[4] = net.minecraft.client.renderer.entity.RenderManager.func_147936_a(RenderManager.java:271)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[5] = net.minecraft.client.renderer.entity.RenderManager.func_147937_a(RenderManager.java:244)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[6] = net.minecraft.client.renderer.RenderGlobal.func_147589_a(RenderGlobal.java:471)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[7] = net.minecraft.client.renderer.EntityRenderer.func_78471_a(EntityRenderer.java:1224)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[8] = net.minecraft.client.renderer.EntityRenderer.func_78480_b(EntityRenderer.java:1015)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[9] = net.minecraft.client.Minecraft.func_71411_J(Minecraft.java:1001)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[10] = net.minecraft.client.Minecraft.func_99999_d(Minecraft.java:898)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[11] = net.minecraft.client.main.Main.main(SourceFile:148)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[12] = sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[13] = sun.reflect.NativeMethodAccessorImpl.invoke(Unknown Source)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[14] = sun.reflect.DelegatingMethodAccessorImpl.invoke(Unknown Source)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[15] = java.lang.reflect.Method.invoke(Unknown Source)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[16] = net.minecraft.launchwrapper.Launch.launch(Launch.java:135)
[17:15:21] [Client thread/INFO] [STDOUT]: [unicodefontfixer.RenderingAdapter$Debugger:adjust:56]: stackTrace[17] = net.minecraft.launchwrapper.Launch.main(Launch.java:28)
[17:15:21] [Server thread/INFO]: Saving and pausing game...
[17:15:21] [Server thread/INFO]: Saving chunks for level '新的世界'/Overworld
[17:15:21] [Server thread/INFO] [STDOUT]: [CoroUtil.world.WorldDirector:writeToFile:211]: writing nbt, generatedTown: false
[17:15:21] [Server thread/INFO] [STDOUT]: [CoroUtil.world.WorldDirector:writeToFile:219]: saveFolder: C:\Users\Chiba\AppData\Roaming\.minecraft\saves\新的世界\CoroUtil\World\
[17:15:21] [Server thread/INFO]: Saving chunks for level '新的世界'/Nether
[17:15:21] [Server thread/INFO]: Saving chunks for level '新的世界'/The End
[17:15:21] [Server thread/INFO]: Saving chunks for level '新的世界'/FZHammer
[17:15:21] [Server thread/INFO]: Saving chunks for level '新的世界'/Bedrock
[17:15:21] [Server thread/INFO]: Saving chunks for level '新的世界'/The Outer Lands
[17:15:21] [Server thread/INFO]: Saving chunks for level '新的世界'/Underdark
[17:15:21] [Server thread/INFO]: Saving chunks for level '新的世界'/The Last Millenium
Adjusting clock screw. Server differential is 5607 ms.
Adjusting clock screw. Server differential is 5607 ms.
[17:15:23] [Client thread/INFO] [ProjectE]: Receiving EMC data from server.
[17:15:23] [Client thread/INFO] [ProjectE]: Received all packets!
[17:15:24] [Client thread/ERROR] [NotEnoughItems]: Failed to find identifier for: mods.flammpfeil.slashblade.ItemSWaeponMaterial@385db729
[17:15:24] [ProjectE Update Checker Client/INFO] [ProjectE]: Mod is updated.
[17:15:27] [Client thread/INFO] [Forestry]: Loading: Forestry NEI Integration
[17:15:27] [Client thread/INFO] [STDOUT]: [ic2.neiIntegration.core.NEIIC2Config:loadConfig:37]: IC2 NEI Submodule initialized
[17:15:27] [Client thread/INFO] [extrautils]: Added NEI integration
[17:15:27] [Client thread/INFO] [STDOUT]: [advsolar.client.nei.NEIASPConfig:loadConfig:10]: [Advanced Solar Panels]: Loading NEI compatibility...
[17:15:28] [Client thread/INFO] [Waila]: Received server authentication msg. Remote sync will be activated
[17:15:28] [Client thread/INFO] [simplyjetpacks]: Received server configuration
[17:15:28] [Client thread/INFO] [ArsMagica2]: Received player login packet.
[17:15:28] [Client thread/INFO]: [CHAT] ?世神任?: 章?"?找圣人": 未?始. 章?"?找?金??": 未?始. 章?"?落的?王": 未?始.  ?? 'M' ?得更多信息或打?Mill?naire?助.
[17:15:28] [Client thread/INFO]: [CHAT] Mill?naire 6.0.0已?入. 在周?探索并按 'V' ??定位村庄.
[17:15:28] [Client thread/INFO]: [CHAT] ?????容.
[SMC INF]Expand tesselator buffer 131072
[SMC INF]Expand tesselator buffer 262144
[SMC INF]Expand tesselator buffer 524288
[17:15:28] [Client thread/INFO]: [CHAT] §6[Levels] §7等?系?模?有新版本可更新!??以下网址更新最新中文版http://www.mcfensi.cn/forum.php?mod=viewthread&tid=135
[17:15:30] [Client thread/INFO] [inventorytweaks]: net.minecraft.client.gui.GuiIngameMenu
[17:15:30] [Server thread/INFO]: Saving and pausing game...
[17:15:30] [Server thread/INFO]: Saving chunks for level '新的世界'/Overworld
[17:15:30] [Server thread/INFO] [STDOUT]: [CoroUtil.world.WorldDirector:writeToFile:211]: writing nbt, generatedTown: false
[17:15:30] [Server thread/INFO] [STDOUT]: [CoroUtil.world.WorldDirector:writeToFile:219]: saveFolder: C:\Users\Chiba\AppData\Roaming\.minecraft\saves\新的世界\CoroUtil\World\
[17:15:30] [Server thread/INFO]: Saving chunks for level '新的世界'/Nether
[17:15:30] [Server thread/INFO]: Saving chunks for level '新的世界'/The End
[17:15:30] [Server thread/INFO]: Saving chunks for level '新的世界'/FZHammer
[17:15:30] [Server thread/INFO]: Saving chunks for level '新的世界'/Bedrock
[17:15:30] [Server thread/INFO]: Saving chunks for level '新的世界'/The Outer Lands
[17:15:30] [Server thread/INFO]: Saving chunks for level '新的世界'/Underdark
[17:15:30] [Server thread/INFO]: Saving chunks for level '新的世界'/The Last Millenium
[17:15:32] [Netty Client IO #0/INFO] [THAUMCRAFT]: Restoring client configs.
[17:15:32] [Netty Client IO #0/INFO] [EnderCore]: Reset configs to client values for com.enderio.core.common.config.ConfigHandler
[17:15:32] [Netty Client IO #0/INFO] [simplyjetpacks]: Loading configuration files
[17:15:32] [Server thread/INFO]: Stopping server
[17:15:32] [Server thread/INFO]: Saving players
[17:15:32] [Server thread/INFO]: Saving worlds
[17:15:32] [Server thread/INFO]: Saving chunks for level '新的世界'/Overworld
[17:15:32] [Server thread/INFO] [STDOUT]: [CoroUtil.world.WorldDirector:writeToFile:211]: writing nbt, generatedTown: false
[17:15:32] [Server thread/INFO] [STDOUT]: [CoroUtil.world.WorldDirector:writeToFile:219]: saveFolder: C:\Users\Chiba\AppData\Roaming\.minecraft\saves\新的世界\CoroUtil\World\
[17:15:32] [Server thread/INFO]: Saving chunks for level '新的世界'/Nether
[17:15:32] [Server thread/INFO]: Saving chunks for level '新的世界'/The End
[17:15:32] [Server thread/INFO]: Saving chunks for level '新的世界'/FZHammer
[17:15:32] [Server thread/INFO]: Saving chunks for level '新的世界'/Bedrock
[17:15:32] [Server thread/INFO]: Saving chunks for level '新的世界'/The Outer Lands
[17:15:32] [Server thread/INFO]: Saving chunks for level '新的世界'/Underdark
[17:15:32] [Server thread/INFO]: Saving chunks for level '新的世界'/The Last Millenium
[17:15:32] [Server thread/INFO] [FML]: Unloading dimension 0
[17:15:32] [Server thread/INFO] [FML]: Unloading dimension -1
[17:15:32] [Server thread/INFO] [FML]: Unloading dimension 1
[17:15:32] [Server thread/INFO] [FML]: Unloading dimension -7
[17:15:32] [Server thread/INFO] [FML]: Unloading dimension -19
[17:15:32] [Server thread/INFO] [FML]: Unloading dimension -42
[17:15:32] [Server thread/INFO] [FML]: Unloading dimension -100
[17:15:32] [Server thread/INFO] [FML]: Unloading dimension -112
[17:15:33] [Server thread/INFO] [FML]: Applying holder lookups
[17:15:33] [Server thread/INFO] [FML]: Holder lookups applied
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: net.minecraft.util.ReportedException: Rendering entity in world
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at net.minecraft.client.renderer.entity.RenderManager.func_147939_a(RenderManager.java:339)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at net.minecraft.client.renderer.entity.RenderManager.func_147940_a(RenderManager.java:276)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at bspkrs.client.util.EntityUtils.drawEntityOnScreen(EntityUtils.java:187)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at bspkrs.bspkrscore.fml.BSMainMenuRenderTicker.onTick(BSMainMenuRenderTicker.java:92)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at cpw.mods.fml.common.eventhandler.ASMEventHandler_1238_BSMainMenuRenderTicker_onTick_RenderTickEvent.invoke(.dynamic)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at cpw.mods.fml.common.eventhandler.ASMEventHandler.invoke(ASMEventHandler.java:54)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at cpw.mods.fml.common.eventhandler.EventBus.post(EventBus.java:140)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at cpw.mods.fml.common.FMLCommonHandler.onRenderTickStart(FMLCommonHandler.java:335)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at net.minecraft.client.Minecraft.func_71411_J(Minecraft.java:999)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at net.minecraft.client.Minecraft.func_99999_d(Minecraft.java:898)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at net.minecraft.client.main.Main.main(SourceFile:148)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at sun.reflect.NativeMethodAccessorImpl.invoke(Unknown Source)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at sun.reflect.DelegatingMethodAccessorImpl.invoke(Unknown Source)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at java.lang.reflect.Method.invoke(Unknown Source)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at net.minecraft.launchwrapper.Launch.launch(Launch.java:135)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at net.minecraft.launchwrapper.Launch.main(Launch.java:28)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: Caused by: java.lang.NullPointerException
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at net.gobbob.mobends.data.EntityData.<init>(EntityData.java:38)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at net.gobbob.mobends.data.Data_Player.<init>(Data_Player.java:44)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at net.gobbob.mobends.data.Data_Player.get(Data_Player.java:78)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at net.gobbob.mobends.client.renderer.entity.RenderBendsPlayer.func_76986_a(RenderBendsPlayer.java:185)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at net.minecraft.client.renderer.entity.RenderPlayer.func_76986_a(RenderPlayer.java:521)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	at net.minecraft.client.renderer.entity.RenderManager.func_147939_a(RenderManager.java:293)
[17:15:33] [Client thread/INFO] [STDERR]: [java.lang.Throwable$WrappedPrintStream:println:-1]: 	... 16 more
[17:15:33] [Server thread/INFO] [ProjectE]: Completed server-stop actions.
[17:15:33] [pool-8-thread-1/INFO] [EnderIO]: ServerChannelRegister: Dimensional Transceiver data saved to C:\Users\Chiba\AppData\Roaming\.minecraft\saves\新的世界\enderio\dimensionalTransceiver.json
[17:15:33] [Server thread/INFO] [STDOUT]: [CoroUtil.world.WorldDirector:writeToFile:211]: writing nbt, generatedTown: false
[17:15:33] [Server thread/INFO] [STDOUT]: [CoroUtil.world.WorldDirector:writeToFile:219]: saveFolder: C:\Users\Chiba\AppData\Roaming\.minecraft\saves\新的世界\CoroUtil\World\
[17:15:33] [Client thread/INFO] [MapWriter]: Mw.close: closing...
[17:15:33] [Client thread/INFO] [MapWriter]: waiting for 211 tasks to finish...
[17:15:34] [Client thread/INFO] [MapWriter]: done
[17:15:38] [Server thread/INFO]: Starting integrated minecraft server version 1.7.10
[17:15:38] [Server thread/INFO]: Generating keypair
[17:15:38] [Server thread/WARN] [worldedit]: FMLServerStartingEvent occurred when FMLServerStoppingEvent hasn't
[17:15:38] [Server thread/INFO] [FML]: Injecting existing block and item data into this server instance
[17:15:38] [Server thread/INFO] [FML]: Injecting new block and item data into this server instance.
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockInventoryPanel: 1848 (init) -> 2177 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockTransceiver: 1846 (init) -> 2178 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockEndermanSkull: 1872 (init) -> 2179 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockTelePad: 1851 (init) -> 2180 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPaintedFence: 1829 (init) -> 2181 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockHootch: 1874 (init) -> 2182 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockEnchanter: 1861 (init) -> 2183 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPaintedCarpet: 1837 (init) -> 2184 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockTank: 1843 (init) -> 2185 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockEnderRail: 1869 (init) -> 2186 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockCombustionGenerator: 1821 (init) -> 2187 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPaintedDoubleSlab: 1834 (init) -> 2188 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockKillerJoe: 1855 (init) -> 2189 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockSagMill: 1824 (init) -> 2190 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockFusedQuartz: 1868 (init) -> 2191 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockSoulBinder: 1853 (init) -> 2192 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockCrafter: 1835 (init) -> 2193 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockLiquid_sunshine: 1877 (init) -> 2194 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockZombieGenerator: 1822 (init) -> 2195 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockInhibitorObelisk: 1860 (init) -> 2196 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockWirelessCharger: 1841 (init) -> 2197 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockCloud_seed_concentrated: 1879 (init) -> 2198 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPaintedWall: 1831 (init) -> 2199 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockLightNode: 1866 (init) -> 2200 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockFarmStation: 1840 (init) -> 2201 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockFire_water: 1876 (init) -> 2202 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockAlloySmelter: 1825 (init) -> 2203 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockVacuumChest: 1845 (init) -> 2204 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockDarkSteelAnvil: 1863 (init) -> 2205 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPainter: 1828 (init) -> 2206 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockEnderIo: 1849 (init) -> 2207 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockAttractor: 1856 (init) -> 2208 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockHyperCube: 1842 (init) -> 2209 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockReinforcedObsidian: 1867 (init) -> 2210 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockConduitBundle: 1870 (init) -> 2211 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockNutrient_distillation: 1873 (init) -> 2212 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPaintedStair: 1832 (init) -> 2213 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockReservoir: 1844 (init) -> 2214 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockIngotStorage: 1880 (init) -> 2215 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPaintedGlowstone: 1836 (init) -> 2216 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockCapacitorBank: 1826 (init) -> 2217 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockVat: 1838 (init) -> 2218 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockWeatherObelisk: 1859 (init) -> 2219 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPaintedFenceGate: 1830 (init) -> 2220 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockDarkIronBars: 1881 (init) -> 2221 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockSolarPanel: 1823 (init) -> 2222 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockExperienceObelisk: 1858 (init) -> 2223 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPaintedSlab: 1833 (init) -> 2224 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockSliceAndSplice: 1852 (init) -> 2225 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockSpawnGuard: 1857 (init) -> 2226 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockTravelAnchor: 1850 (init) -> 2227 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPoweredSpawner: 1854 (init) -> 2228 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockStirlingGenerator: 1820 (init) -> 2229 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPowerMonitor: 1839 (init) -> 2230 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockBuffer: 1847 (init) -> 2231 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockElectricLight: 1865 (init) -> 2232 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockCloud_seed: 1878 (init) -> 2233 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockConduitFacade: 1871 (init) -> 2234 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockDarkSteelLadder: 1864 (init) -> 2235 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockRocket_fuel: 1875 (init) -> 2236 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockDarkSteelPressurePlate: 1862 (init) -> 2237 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockCapBank: 1827 (init) -> 2238 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemFunctionUpgrade: 7168 (init) -> 7704 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockEndermanSkull: 1872 (init) -> 2179 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockTelePad: 1851 (init) -> 2180 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemMagnet: 7198 (init) -> 7705 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPaintedFence: 1829 (init) -> 2181 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockHootch: 1874 (init) -> 2182 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockEnchanter: 1861 (init) -> 2183 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockEnderRail: 1869 (init) -> 2186 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:bucketCloud_seed: 7180 (init) -> 7706 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPaintedDoubleSlab: 1834 (init) -> 2188 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockKillerJoe: 1855 (init) -> 2189 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockSagMill: 1824 (init) -> 2190 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockSoulBinder: 1853 (init) -> 2192 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemMEConduit: 7162 (init) -> 7707 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockCrafter: 1835 (init) -> 2193 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemPowerConduit: 7159 (init) -> 7708 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:bucketHootch: 7176 (init) -> 7709 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockLiquid_sunshine: 1877 (init) -> 2194 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockZombieGenerator: 1822 (init) -> 2195 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemFusedQuartzFrame: 7154 (init) -> 7710 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:bucketLiquid_sunshine: 7179 (init) -> 7711 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemXpTransfer: 7186 (init) -> 7712 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockCloud_seed_concentrated: 1879 (init) -> 2198 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPaintedWall: 1831 (init) -> 2199 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockDarkSteelAnvil: 1863 (init) -> 2205 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:item.darkSteel_axe: 7196 (init) -> 7713 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockEnderIo: 1849 (init) -> 2207 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockHyperCube: 1842 (init) -> 2209 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockReinforcedObsidian: 1867 (init) -> 2210 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockNutrient_distillation: 1873 (init) -> 2212 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockReservoir: 1844 (init) -> 2214 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemMaterial: 7171 (init) -> 7714 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockCapacitorBank: 1826 (init) -> 2217 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockVat: 1838 (init) -> 2218 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:item.darkSteel_boots: 7193 (init) -> 7715 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockWeatherObelisk: 1859 (init) -> 2219 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:bucketRocket_fuel: 7177 (init) -> 7716 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPaintedFenceGate: 1830 (init) -> 2220 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemBasicFilterUpgrade: 7163 (init) -> 7717 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemFrankenSkull: 7157 (init) -> 7718 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockSolarPanel: 1823 (init) -> 2222 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockExperienceObelisk: 1858 (init) -> 2223 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockSpawnGuard: 1857 (init) -> 2226 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockTravelAnchor: 1850 (init) -> 2227 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockStirlingGenerator: 1820 (init) -> 2229 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemEnderface: 7183 (init) -> 7719 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockBuffer: 1847 (init) -> 2231 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockConduitFacade: 1871 (init) -> 2234 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockDarkSteelLadder: 1864 (init) -> 2235 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:bucketNutrient_distillation: 7175 (init) -> 7720 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:bucketFire_water: 7178 (init) -> 7721 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemEnderFood: 7188 (init) -> 7722 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockRocket_fuel: 1875 (init) -> 2236 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:item.darkSteel_sword: 7194 (init) -> 7723 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockDarkSteelPressurePlate: 1862 (init) -> 2237 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:item.darkSteel_helmet: 7190 (init) -> 7724 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockCapBank: 1827 (init) -> 2238 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemYetaWrench: 7182 (init) -> 7725 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockInventoryPanel: 1848 (init) -> 2177 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockTransceiver: 1846 (init) -> 2178 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemMachinePart: 7170 (init) -> 7726 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemSoulVessel: 7187 (init) -> 7727 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPaintedCarpet: 1837 (init) -> 2184 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemExistingItemFilter: 7164 (init) -> 7728 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemModItemFilter: 7165 (init) -> 7729 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockTank: 1843 (init) -> 2185 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:item.darkSteel_chestplate: 7191 (init) -> 7730 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockCombustionGenerator: 1821 (init) -> 2187 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemLiquidConduit: 7160 (init) -> 7731 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemPowderIngot: 7173 (init) -> 7732 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:bucketXpjuice: 7174 (init) -> 7733 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockFusedQuartz: 1868 (init) -> 2191 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemConduitFacade: 7155 (init) -> 7734 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemBrokenSpawner: 7156 (init) -> 7735 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemExtractSpeedUpgrade: 7167 (init) -> 7736 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemBasicCapacitor: 7169 (init) -> 7737 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:item.darkSteel_shears: 7197 (init) -> 7738 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:bucketCloud_seed_concentrated: 7181 (init) -> 7739 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockInhibitorObelisk: 1860 (init) -> 2196 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockWirelessCharger: 1841 (init) -> 2197 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemPowerItemFilter: 7166 (init) -> 7740 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockLightNode: 1866 (init) -> 2200 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockFarmStation: 1840 (init) -> 2201 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockFire_water: 1876 (init) -> 2202 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:item.darkSteel_pickaxe: 7195 (init) -> 7741 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockAlloySmelter: 1825 (init) -> 2203 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockVacuumChest: 1845 (init) -> 2204 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:item.darkSteel_leggings: 7192 (init) -> 7742 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPainter: 1828 (init) -> 2206 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemCoordSelector: 7153 (init) -> 7743 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockAttractor: 1856 (init) -> 2208 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemTravelStaff: 7184 (init) -> 7744 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockConduitBundle: 1870 (init) -> 2211 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPaintedStair: 1832 (init) -> 2213 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockIngotStorage: 1880 (init) -> 2215 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPaintedGlowstone: 1836 (init) -> 2216 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemGliderWing: 7189 (init) -> 7745 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockDarkIronBars: 1881 (init) -> 2221 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemItemConduit: 7161 (init) -> 7746 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemAlloy: 7172 (init) -> 7747 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPaintedSlab: 1833 (init) -> 2224 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockSliceAndSplice: 1852 (init) -> 2225 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPoweredSpawner: 1854 (init) -> 2228 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockPowerMonitor: 1839 (init) -> 2230 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemRedstoneConduit: 7158 (init) -> 7748 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockElectricLight: 1865 (init) -> 2232 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:blockCloud_seed: 1878 (init) -> 2233 (map).
[17:15:38] [Server thread/INFO] [FML]: Injected new block/item EnderIO:itemConduitProbe: 7185 (init) -> 7749 (map).
[17:15:38] [Server thread/INFO] [FML]: Applying holder lookups
[17:15:38] [Server thread/INFO] [FML]: Holder lookups applied
[17:15:38] [Server thread/INFO] [FML]: Loading dimension 0 (Chiba2) (net.minecraft.server.integrated.IntegratedServer@41b7625d)
[17:15:38] [Server thread/INFO] [FML]: Loading dimension -7 (Chiba2) (net.minecraft.server.integrated.IntegratedServer@41b7625d)
[17:15:39] [Server thread/ERROR] [FML]: Exception caught during firing event net.minecraftforge.event.world.WorldEvent$Load@3e696785:
net.minecraft.util.ReportedException: Loading NBT data
	at net.minecraft.nbt.CompressedStreamTools.func_152455_a(CompressedStreamTools.java:179) ~[du.class:?]
	at net.minecraft.nbt.CompressedStreamTools.func_152456_a(CompressedStreamTools.java:125) ~[du.class:?]
	at net.minecraft.nbt.CompressedStreamTools.func_74796_a(CompressedStreamTools.java:34) ~[du.class:?]
	at darkknight.jewelrycraft.events.EntityEventHandler.onWorldLoad(EntityEventHandler.java:438) ~[EntityEventHandler.class:?]
	at cpw.mods.fml.common.eventhandler.ASMEventHandler_42_EntityEventHandler_onWorldLoad_Load.invoke(.dynamic) ~[?:?]
	at cpw.mods.fml.common.eventhandler.ASMEventHandler.invoke(ASMEventHandler.java:54) ~[ASMEventHandler.class:?]
	at cpw.mods.fml.common.eventhandler.EventBus.post(EventBus.java:140) [EventBus.class:?]
	at net.minecraft.server.integrated.IntegratedServer.func_71247_a(IntegratedServer.java:73) [bsx.class:?]
	at net.minecraft.server.integrated.IntegratedServer.func_71197_b(IntegratedServer.java:92) [bsx.class:?]
	at net.minecraft.server.MinecraftServer.run(MinecraftServer.java:387) [MinecraftServer.class:?]
	at net.minecraft.server.MinecraftServer$2.run(MinecraftServer.java:685) [?:?]
Caused by: java.io.EOFException: Unexpected end of ZLIB input stream
	at java.util.zip.InflaterInputStream.fill(Unknown Source) ~[?:1.8.0_102]
	at java.util.zip.InflaterInputStream.read(Unknown Source) ~[?:1.8.0_102]
	at java.util.zip.GZIPInputStream.read(Unknown Source) ~[?:1.8.0_102]
	at java.io.BufferedInputStream.fill(Unknown Source) ~[?:1.8.0_102]
	at java.io.BufferedInputStream.read1(Unknown Source) ~[?:1.8.0_102]
	at java.io.BufferedInputStream.read(Unknown Source) ~[?:1.8.0_102]
	at java.io.DataInputStream.readFully(Unknown Source) ~[?:1.8.0_102]
	at java.io.DataInputStream.readUTF(Unknown Source) ~[?:1.8.0_102]
	at java.io.DataInputStream.readUTF(Unknown Source) ~[?:1.8.0_102]
	at net.minecraft.nbt.NBTTagCompound.func_152448_b(NBTTagCompound.java:388) ~[dh.class:?]
	at net.minecraft.nbt.NBTTagCompound.func_152446_a(NBTTagCompound.java:50) ~[dh.class:?]
	at net.minecraft.nbt.CompressedStreamTools.func_152455_a(CompressedStreamTools.java:170) ~[du.class:?]
	... 10 more
[17:15:39] [Server thread/ERROR] [FML]: Index: 9 Listeners:
[17:15:39] [Server thread/ERROR] [FML]: 0: HIGHEST
[17:15:39] [Server thread/ERROR] [FML]: 1: ASM: net.minecraftforge.common.ForgeInternalHandler@629e54dd onDimensionLoad(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 2: NORMAL
[17:15:39] [Server thread/ERROR] [FML]: 3: ASM: factorization.rendersorting.RenderSorter@2841260e inject(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 4: ASM: factorization.rendersorting.RenderSorter@5bbf6057 inject(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 5: ASM: factorization.rendersorting.RenderSorter@29bc0b9f inject(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 6: ASM: factorization.rendersorting.RenderSorter@7a4527d9 inject(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 7: ASM: factorization.rendersorting.RenderSorter@6e98205e inject(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 8: ASM: factorization.rendersorting.RenderSorter@1570ca6e inject(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 9: ASM: darkknight.jewelrycraft.events.EntityEventHandler@7db81aa onWorldLoad(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 10: ASM: thaumcraft.common.lib.events.EventHandlerWorld@6618a72c worldLoad(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 11: ASM: vazkii.botania.common.block.BlockPistonRelay@7d4c45f3 onWorldLoad(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 12: ASM: forestry.core.EventHandlerCore@2ee0dd06 handleWorldLoad(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 13: ASM: codechicken.enderstorage.api.EnderStorageManager$EnderStorageSaveHandler@4179972f onWorldLoad(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 14: ASM: codechicken.enderstorage.storage.liquid.TankSynchroniser@3032b238 onWorldLoad(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 15: ASM: mcp.mobius.betterbarrels.bspace.BBEventHandler@4c929148 onWorldLoad(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 16: ASM: codechicken.nei.ServerHandler@61a42a11 loadEvent(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 17: ASM: mods.flammpfeil.slashblade.StatManager@24bd1aa6 WoldLoadEvent(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 18: ASM: moreinventory.handler.MIMEventHooks@3051c7e3 onWorldLoad(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 19: ASM: mapwriter.forge.EventHandler@6d403f46 eventWorldLoad(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 20: ASM: shetiphian.endertanks.common.misc.TankFunctions@4a2d3db5 worldLoad(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 21: ASM: org.millenaire.common.forge.MillEventController@402e833b worldLoaded(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 22: ASM: CoroUtil.forge.EventHandlerForge@60d5b162 worldLoad(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 23: ASM: codechicken.lib.world.WorldExtensionManager$WorldExtensionEventHandler@7ddea4bb onWorldLoad(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR] [FML]: 24: ASM: mods.flammpfeil.slashblade.stats.AchievementList@60482a36 worldLoadEvent(Lnet/minecraftforge/event/world/WorldEvent$Load;)V
[17:15:39] [Server thread/ERROR]: Encountered an unexpected exception
net.minecraft.util.ReportedException: Loading NBT data
	at net.minecraft.nbt.CompressedStreamTools.func_152455_a(CompressedStreamTools.java:179) ~[du.class:?]
	at net.minecraft.nbt.CompressedStreamTools.func_152456_a(CompressedStreamTools.java:125) ~[du.class:?]
	at net.minecraft.nbt.CompressedStreamTools.func_74796_a(CompressedStreamTools.java:34) ~[du.class:?]
	at darkknight.jewelrycraft.events.EntityEventHandler.onWorldLoad(EntityEventHandler.java:438) ~[EntityEventHandler.class:?]
	at cpw.mods.fml.common.eventhandler.ASMEventHandler_42_EntityEventHandler_onWorldLoad_Load.invoke(.dynamic) ~[?:?]
	at cpw.mods.fml.common.eventhandler.ASMEventHandler.invoke(ASMEventHandler.java:54) ~[ASMEventHandler.class:?]
	at cpw.mods.fml.common.eventhandler.EventBus.post(EventBus.java:140) ~[EventBus.class:?]
	at net.minecraft.server.integrated.IntegratedServer.func_71247_a(IntegratedServer.java:73) ~[bsx.class:?]
	at net.minecraft.server.integrated.IntegratedServer.func_71197_b(IntegratedServer.java:92) ~[bsx.class:?]
	at net.minecraft.server.MinecraftServer.run(MinecraftServer.java:387) [MinecraftServer.class:?]
	at net.minecraft.server.MinecraftServer$2.run(MinecraftServer.java:685) [?:?]
Caused by: java.io.EOFException: Unexpected end of ZLIB input stream
	at java.util.zip.InflaterInputStream.fill(Unknown Source) ~[?:1.8.0_102]
	at java.util.zip.InflaterInputStream.read(Unknown Source) ~[?:1.8.0_102]
	at java.util.zip.GZIPInputStream.read(Unknown Source) ~[?:1.8.0_102]
	at java.io.BufferedInputStream.fill(Unknown Source) ~[?:1.8.0_102]
	at java.io.BufferedInputStream.read1(Unknown Source) ~[?:1.8.0_102]
	at java.io.BufferedInputStream.read(Unknown Source) ~[?:1.8.0_102]
	at java.io.DataInputStream.readFully(Unknown Source) ~[?:1.8.0_102]
	at java.io.DataInputStream.readUTF(Unknown Source) ~[?:1.8.0_102]
	at java.io.DataInputStream.readUTF(Unknown Source) ~[?:1.8.0_102]
	at net.minecraft.nbt.NBTTagCompound.func_152448_b(NBTTagCompound.java:388) ~[dh.class:?]
	at net.minecraft.nbt.NBTTagCompound.func_152446_a(NBTTagCompound.java:50) ~[dh.class:?]
	at net.minecraft.nbt.CompressedStreamTools.func_152455_a(CompressedStreamTools.java:170) ~[du.class:?]
	... 10 more
[17:15:39] [Server thread/ERROR]: This crash report has been saved to: C:\Users\Chiba\AppData\Roaming\.minecraft\crash-reports\crash-2016-09-11_17.15.39-server.txt
[17:15:39] [Server thread/INFO] [FML]: Applying holder lookups
[17:15:39] [Server thread/INFO] [FML]: Holder lookups applied
[17:15:39] [Server thread/INFO] [ProjectE]: Completed server-stop actions.
[17:15:39] [pool-8-thread-1/INFO] [EnderIO]: ServerChannelRegister: Dimensional Transceiver data saved to C:\Users\Chiba\AppData\Roaming\.minecraft\saves\Chiba2\enderio\dimensionalTransceiver.json
[17:15:39] [Server thread/INFO] [STDOUT]: [CoroUtil.world.WorldDirector:writeToFile:211]: writing nbt, generatedTown: false
[17:15:39] [Server thread/INFO] [STDOUT]: [CoroUtil.world.WorldDirector:writeToFile:219]: saveFolder: C:\Users\Chiba\AppData\Roaming\.minecraft\saves\Chiba2\CoroUtil\World\
[17:15:39] [Server thread/INFO] [FML]: The state engine was in incorrect state SERVER_STARTING and forced into state SERVER_STOPPED. Errors may have been discarded.
[17:15:39] [Client thread/INFO] [STDOUT]: [net.minecraft.client.Minecraft:func_71377_b:349]: ---- Minecraft Crash Report ----
// Daisy, daisy...

Time: 2016/9/11 下午 5:15
Description: Loading NBT data

java.io.EOFException: Unexpected end of ZLIB input stream
	at java.util.zip.InflaterInputStream.fill(Unknown Source)
	at java.util.zip.InflaterInputStream.read(Unknown Source)
	at java.util.zip.GZIPInputStream.read(Unknown Source)
	at java.io.BufferedInputStream.fill(Unknown Source)
	at java.io.BufferedInputStream.read1(Unknown Source)
	at java.io.BufferedInputStream.read(Unknown Source)
	at java.io.DataInputStream.readFully(Unknown Source)
	at java.io.DataInputStream.readUTF(Unknown Source)
	at java.io.DataInputStream.readUTF(Unknown Source)
	at net.minecraft.nbt.NBTTagCompound.func_152448_b(NBTTagCompound.java:388)
	at net.minecraft.nbt.NBTTagCompound.func_152446_a(NBTTagCompound.java:50)
	at net.minecraft.nbt.CompressedStreamTools.func_152455_a(CompressedStreamTools.java:170)
	at net.minecraft.nbt.CompressedStreamTools.func_152456_a(CompressedStreamTools.java:125)
	at net.minecraft.nbt.CompressedStreamTools.func_74796_a(CompressedStreamTools.java:34)
	at darkknight.jewelrycraft.events.EntityEventHandler.onWorldLoad(EntityEventHandler.java:438)
	at cpw.mods.fml.common.eventhandler.ASMEventHandler_42_EntityEventHandler_onWorldLoad_Load.invoke(.dynamic)
	at cpw.mods.fml.common.eventhandler.ASMEventHandler.invoke(ASMEventHandler.java:54)
	at cpw.mods.fml.common.eventhandler.EventBus.post(EventBus.java:140)
	at net.minecraft.server.integrated.IntegratedServer.func_71247_a(IntegratedServer.java:73)
	at net.minecraft.server.integrated.IntegratedServer.func_71197_b(IntegratedServer.java:92)
	at net.minecraft.server.MinecraftServer.run(MinecraftServer.java:387)
	at net.minecraft.server.MinecraftServer$2.run(MinecraftServer.java:685)


A detailed walkthrough of the error, its code path and all known details is as follows:
---------------------------------------------------------------------------------------

-- Head --
Stacktrace:
	at java.util.zip.InflaterInputStream.fill(Unknown Source)
	at java.util.zip.InflaterInputStream.read(Unknown Source)
	at java.util.zip.GZIPInputStream.read(Unknown Source)
	at java.io.BufferedInputStream.fill(Unknown Source)
	at java.io.BufferedInputStream.read1(Unknown Source)
	at java.io.BufferedInputStream.read(Unknown Source)
	at java.io.DataInputStream.readFully(Unknown Source)
	at java.io.DataInputStream.readUTF(Unknown Source)
	at java.io.DataInputStream.readUTF(Unknown Source)
	at net.minecraft.nbt.NBTTagCompound.func_152448_b(NBTTagCompound.java:388)
	at net.minecraft.nbt.NBTTagCompound.func_152446_a(NBTTagCompound.java:50)

-- NBT Tag --
Details:
	Tag name: [UNNAMED TAG]
	Tag type: 10
Stacktrace:
	at net.minecraft.nbt.CompressedStreamTools.func_152455_a(CompressedStreamTools.java:170)
	at net.minecraft.nbt.CompressedStreamTools.func_152456_a(CompressedStreamTools.java:125)
	at net.minecraft.nbt.CompressedStreamTools.func_74796_a(CompressedStreamTools.java:34)
	at darkknight.jewelrycraft.events.EntityEventHandler.onWorldLoad(EntityEventHandler.java:438)
	at cpw.mods.fml.common.eventhandler.ASMEventHandler_42_EntityEventHandler_onWorldLoad_Load.invoke(.dynamic)
	at cpw.mods.fml.common.eventhandler.ASMEventHandler.invoke(ASMEventHandler.java:54)
	at cpw.mods.fml.common.eventhandler.EventBus.post(EventBus.java:140)
	at net.minecraft.server.integrated.IntegratedServer.func_71247_a(IntegratedServer.java:73)
	at net.minecraft.server.integrated.IntegratedServer.func_71197_b(IntegratedServer.java:92)
	at net.minecraft.server.MinecraftServer.run(MinecraftServer.java:387)
	at net.minecraft.server.MinecraftServer$2.run(MinecraftServer.java:685)

-- System Details --
Details:
	Minecraft Version: 1.7.10
	Operating System: Windows 7 (amd64) version 6.1
	Java Version: 1.8.0_102, Oracle Corporation
	Java VM Version: Java HotSpot(TM) 64-Bit Server VM (mixed mode), Oracle Corporation
	Memory: 1101668912 bytes (1050 MB) / 2504564736 bytes (2388 MB) up to 17110138880 bytes (16317 MB)
	Mod Pack: Unknown / None
	LiteLoader Mods: 2 loaded mod(s)
          - Macro / Keybind Mod version 0.10.12
          - VoxelMap version 1.2.3
	LaunchWrapper: 59 active transformer(s)
          - Transformer: cpw.mods.fml.common.asm.transformers.PatchingTransformer
          - Transformer: cpw.mods.fml.common.asm.transformers.MarkerTransformer
          - Transformer: cpw.mods.fml.common.asm.transformers.SideTransformer
          - Transformer: cpw.mods.fml.common.asm.transformers.EventSubscriptionTransformer
          - Transformer: net.minecraftforge.classloading.FluidIdTransformer
          - Transformer: am2.preloader.BytecodeTransformers
          - Transformer: lain.mods.inputfix.InputFixTransformer
          - Transformer: ruby.bamboo.asm.EnumEnchantmentTypeTransformer
          - Transformer: ruby.bamboo.asm.ItemHoeTransformaer
          - Transformer: fastcraft.asm.FastCraftTransformer
          - Transformer: da3dsoul.asm.da3dsoulClassTransformer
          - Transformer: appeng.transformer.asm.ASMIntegration
          - Transformer: codechicken.lib.asm.ClassHeirachyManager
          - Transformer: codechicken.core.asm.InterfaceDependancyTransformer
          - Transformer: codechicken.core.asm.TweakTransformer
          - Transformer: codechicken.core.asm.DelegatedTransformer
          - Transformer: codechicken.core.asm.DefaultImplementationTransformer
          - Transformer: mrtjp.relocation.asm.Transformer
          - Transformer: com.rebelkeithy.dualhotbar.DualHotbarTransformer
          - Transformer: theflogat.technomancy.asm.TechnomancyCoreTransformer
          - Transformer: mcp.mobius.mobiuscore.asm.CoreTransformer
          - Transformer: codechicken.nei.asm.NEITransformer
          - Transformer: invtweaks.forge.asm.ContainerTransformer
          - Transformer: thaumic.tinkerer.preloader.AccessTransformer
          - Transformer: com.mumfrey.liteloader.transformers.event.EventProxyTransformer
          - Transformer: com.mumfrey.liteloader.launch.LiteLoaderTransformer
          - Transformer: com.mumfrey.liteloader.client.transformers.CrashReportTransformer
          - Transformer: factorization.coremod.ASMTransformer
          - Transformer: cpw.mods.fml.common.asm.transformers.DeobfuscationTransformer
          - Transformer: cpw.mods.fml.common.asm.transformers.AccessTransformer
          - Transformer: net.minecraftforge.transformers.ForgeAccessTransformer
          - Transformer: appeng.transformer.asm.ASMTweaker
          - Transformer: codechicken.core.asm.CodeChickenAccessTransformer
          - Transformer: cofh.asm.CoFHAccessTransformer
          - Transformer: factorization.coremod.FzAccessTransformer
          - Transformer: mcp.mobius.mobiuscore.asm.CoreAccessTransformer
          - Transformer: invtweaks.forge.asm.ITAccessTransformer
          - Transformer: thaumic.tinkerer.preloader.AccessTransformer
          - Transformer: cpw.mods.fml.common.asm.transformers.ModAccessTransformer
          - Transformer: cpw.mods.fml.common.asm.transformers.ItemStackTransformer
          - Transformer: cofh.asm.CoFHClassTransformer
          - Transformer: net.darkhax.bookshelf.asm.BookshelfTransformerManager
          - Transformer: shadersmodcore.transform.SMCClassTransformer
          - Transformer: com.enderio.core.common.transform.EnderCoreTransformer
          - Transformer: com.enderio.core.common.transform.EnderCoreTransformerClient
          - Transformer: cpw.mods.fml.common.asm.transformers.TerminalTransformer
          - Transformer: com.mumfrey.liteloader.client.transformers.JoinGamePacketTransformer
          - Transformer: com.mumfrey.liteloader.client.transformers.ServerChatPacketTransformer
          - Transformer: com.mumfrey.liteloader.client.transformers.LiteLoaderEventInjectionTransformer
          - Transformer: com.mumfrey.liteloader.client.transformers.LiteLoaderCallbackInjectionTransformer
          - Transformer: com.mumfrey.liteloader.client.transformers.MinecraftOverlayTransformer
          - Transformer: com.mumfrey.liteloader.client.transformers.LoginSuccessPacketTransformer
          - Transformer: com.mumfrey.liteloader.client.transformers.CustomPayloadPacketTransformer
          - Transformer: com.mumfrey.liteloader.client.transformers.ServerCustomPayloadPacketTransformer
          - Transformer: com.mumfrey.liteloader.client.transformers.ChatPacketTransformer
          - Transformer: com.thevoxelbox.voxelmap.litemod.VoxelMapTransformer
          - Transformer: net.eq2online.macros.transformers.MacrosTransformer
          - Transformer: net.eq2online.macros.transformers.CollectionPacketTransformer
          - Transformer: cpw.mods.fml.common.asm.transformers.ModAPITransformer
	JVM Flags: 8 total; -XX:HeapDumpPath=MojangTricksIntelDriversForPerformance_javaw.exe_minecraft.exe.heapdump -Xmx16G -XX:ParallelGCThreads=8 -Xincgc -XX:+UseConcMarkSweepGC -XX:+CMSIncrementalMode -XX:-UseAdaptiveSizePolicy -Xms2G
	AABB Pool Size: 0 (0 bytes; 0 MB) allocated, 0 (0 bytes; 0 MB) used
	IntCache: cache: 13, tcache: 0, allocated: 15, tallocated: 95
	FML: MCP v9.05 FML v7.10.99.99 Minecraft Forge 10.13.4.1614 140 mods loaded, 140 mods active
	States: 'U' = Unloaded 'L' = Loaded 'C' = Constructed 'H' = Pre-initialized 'I' = Initialized 'J' = Post-initialized 'A' = Available 'D' = Disabled 'E' = Errored
	UCHIJAAAAAAA	mcp{9.05} [Minecraft Coder Pack] (minecraft.jar) 
	UCHIJAAAAAAA	FML{7.10.99.99} [Forge Mod Loader] (forge-1.7.10-10.13.4.1614-1.7.10.jar) 
	UCHIJAAAAAAA	Forge{10.13.4.1614} [Minecraft Forge] (forge-1.7.10-10.13.4.1614-1.7.10.jar) 
	UCHIJAAAAAAA	AM2-Preloader{0.0.3} [AMCore] (minecraft.jar) 
	UCHIJAAAAAAA	InputFix{1.7.x-v2} [InputFix] (minecraft.jar) 
	UCHIJAAAAAAA	bambootransformer{1.0.0} [BambooTransformer] (minecraft.jar) 
	UCHIJAAAAAAA	da3dsoulASMFix{0.1.0} [DA3DSOUL ASM Fixes] (minecraft.jar) 
	UCHIJAAAAAAA	appliedenergistics2-core{rv3-beta-6} [Applied Energistics 2 Core] (minecraft.jar) 
	UCHIJAAAAAAA	CodeChickenCore{1.0.7.47} [CodeChicken Core] (minecraft.jar) 
	UCHIJAAAAAAA	technomCore{0.12.4} [Technomancy Core] (minecraft.jar) 
	UCHIJAAAAAAA	MobiusCore{1.2.5} [MobiusCore] (minecraft.jar) 
	UCHIJAAAAAAA	NotEnoughItems{1.0.5.120} [Not Enough Items] (NotEnoughItems-1.7.10-1.0.5.120-universal.jar) 
	UCHIJAAAAAAA	ThaumicTinkerer-preloader{0.1} [Thaumic Tinkerer Core] (minecraft.jar) 
	UCHIJAAAAAAA	<CoFH ASM>{000} [CoFH ASM] (minecraft.jar) 
	UCHIJAAAAAAA	debug{1.0} [debug] ([Secretmine.net]-《1.7.10》密集?石MOD.jar) 
	UCHIJAAAAAAA	AnimationAPI{1.2.4} [AnimationAPI] (突變生物AnimationAPI-1.7.10-1.2.4.jar) 
	UCHIJAAAAAAA	arsmagica2{1.4.0.009} [Ars Magica 2] (1.7.10_AM2-1.4.0.009-tw-SP.jar) 
	UCHIJAAAAAAA	jewelrycraft2{1.0.11} [Jewelrycraft 2] ([1.7.10] Jewelrycraft2-1.0.11-universal.jar) 
	UCHIJAAAAAAA	BambooMod{Minecraft1.7.10 var2.6.8.3} [BambooMod] ([1.7.10]Bamboo竹.jar) 
	UCHIJAAAAAAA	dungeonpack{1.7.10-1.0} [Dungeon Pack] ([1.7.10]更多地牢——DungeonPack[心?搬?]-V1.0.jar) 
	UCHIJAAAAAAA	multidimensionalores{a1} [Multidimensional Ores] ([Secretmine.net]-《1.7.10》多?度?石MOD.jar) 
	UCHIJAAAAAAA	MiniBosses{v1.1.2} [Mini-Bosses] ([Secretmine.net]-《1.7.10》小BOSS-MOD.jar) 
	UCHIJAAAAAAA	bn{1.0} [BetterNether] ([Secretmine.net]-《1.7.10》更好的地?MOD.jar) 
	UCHIJAAAAAAA	FastCraft{1.21} [FastCraft] ([優化]優化1.7.10算法提高FPS.jar) 
	UCHIJAAAAAAA	lootablebodies{1.3.2} [DrCyano's Lootable Bodies] ([跑屍MOD][1.7.10].jar) 
	UCHIJAAAAAAA	CoFHCore{1.7.10R3.1.3} [CoFH Core] (CoFHCore-[1.7.10]3.1.3-327.jar) 
	UCHIJAAAAAAA	BuildCraft|Core{7.1.17} [BuildCraft] (buildcraft-7.1.17.jar) 
	UCHIJAAAAAAA	BuildCraft|Silicon{7.1.17} [BC Silicon] (buildcraft-7.1.17.jar) 
	UCHIJAAAAAAA	BuildCraft|Transport{7.1.17} [BC Transport] (buildcraft-7.1.17.jar) 
	UCHIJAAAAAAA	BuildCraft|Builders{7.1.17} [BC Builders] (buildcraft-7.1.17.jar) 
	UCHIJAAAAAAA	BuildCraft|Energy{7.1.17} [BC Energy] (buildcraft-7.1.17.jar) 
	UCHIJAAAAAAA	BuildCraft|Factory{7.1.17} [BC Factory] (buildcraft-7.1.17.jar) 
	UCHIJAAAAAAA	Baubles{1.0.1.10} [Baubles] (Baubles-1.7.10-1.0.1.10.jar) 
	UCHIJAAAAAAA	ThermalFoundation{1.7.10R1.2.5} [Thermal Foundation] (TE核心ThermalFoundation-[1.7.10]1.2.5-115.jar) 
	UCHIJAAAAAAA	ThermalExpansion{1.7.10R4.1.4} [Thermal Expansion] (TE主ThermalExpansion-[1.7.10]4.1.4-247.jar) 
	UCHIJAAAAAAA	Additional-Buildcraft-Objects{MC1.7.10-BC7.1release4.0.9} [Additional Buildcraft Objects] (ABO-MC1.7.10-BC7.1release4.0.9.jar) 
	UCHIJAAAAAAA	appliedenergistics2{rv3-beta-6} [Applied Energistics 2] (AE2appliedenergistics2-rv3-beta-6.jar) 
	UCHIJAAAAAAA	Thaumcraft{4.2.3.5} [Thaumcraft] (神秘魔法Thaumcraft-1.7.10-4.2.3.5.jar) 
	UCHIJAAAAAAA	Botania{r1.8-249} [Botania] (Botania r1.8-249.jar) 
	UCHIJAAAAAAA	BuildCraft|Robotics{7.1.17} [BC Robotics] (buildcraft-7.1.17.jar) 
	UCHIJAAAAAAA	factorization.notify{1.0} [Factorization Notification System] (Factorization-1.7.10-0.8.100.jar) 
	UCHIJAAAAAAA	factorization.dimensionalSlice{0.8.100} [Factorization Dimensional Slices] (Factorization-1.7.10-0.8.100.jar) 
	UCHIJAAAAAAA	factorization{0.8.100} [Factorization] (Factorization-1.7.10-0.8.100.jar) 
	UCHIJAAAAAAA	factorization.misc{0.8.100} [Factorization Miscellaneous Nonsense] (Factorization-1.7.10-0.8.100.jar) 
	UCHIJAAAAAAA	fz.scrap{0.8.100} [Scrap] (Factorization-1.7.10-0.8.100.jar) 
	UCHIJAAAAAAA	factorization.truth{0.8.100} [Truth] (Factorization-1.7.10-0.8.100.jar) 
	UCHIJAAAAAAA	IC2{2.2.815-experimental} [IndustrialCraft 2] (工業industrialcraft-2-2.2.815-experimental-tw.jar) 
	UCHIJAAAAAAA	Forestry{4.2.15.63} [Forestry for Minecraft] (forestry_1.7.10-4.2.15.63.jar) 
	UCHIJAAAAAAA	ism{1.4.2 MC-1.7.10} [Instant Structures Mod (ISM)] (ism-1.4.2 MC-1.7.10.jar) 
	UCHIJAAAAAAA	Railcraft{9.12.2.0} [Railcraft] (Railcraft_1.7.10-9.12.2.0.jar) 
	UCHIJAAAAAAA	AWWayofTime{v1.3.3} [Blood Magic: Alchemical Wizardry] (Secretmine.net-《1.7.10》血魔法MOD.jar) 
	UCHIJAAAAAAA	RedstoneArsenal{1.7.10R1.1.2} [Redstone Arsenal] (TE附加RedstoneArsenal-[1.7.10]1.1.2-92.jar) 
	UCHIJAAAAAAA	Mantle{1.7.10-0.3.2.jenkins191} [Mantle] (打鐵Mantle-1.7.10-0.3.2b.jar) 
	UCHIJAAAAAAA	ForgeMultipart{1.2.0.345} [Forge Multipart] (ForgeMultipart-1.7.10-1.2.0.345-universal.jar) 
	UCHIJAAAAAAA	ExtraUtilities{1.2.12} [Extra Utilities] (額外工具extrautilities-1.2.12.jar) 
	UCHIJAAAAAAA	Waila{1.5.10} [Waila] (顯示方塊主MOD][1.7.10].jar) 
	UCHIJAAAAAAA	TConstruct{1.7.10-1.8.8.build988} [Tinkers' Construct] (打鐵TConstruct-1.7.10-1.8.8.jar) 
	UCHIJAAAAAAA	ThaumicTinkerer{unspecified} [Thaumic Tinkerer] (神秘魔法附加ThaumicTinkerer-2.5-1.7.10-164.jar) 
	UCHIJAAAAAAA	MagicBees{2.4.3} [Magic Bees] (magicbees-1.7.10-2.4.3.jar) 
	UCHIJAAAAAAA	gokiStats{1.0.0} [gokiStats] (Mcmap.cc-[RPG基?技能][1.7.10].jar) 
	UCHIJAAAAAAA	levelup{0.6} [Level Up!] (Mcmap.cc-[RPG??][1.7.10].jar) 
	UCHIJAAAAAAA	zyinhud{1.3.9} [Zyin's HUD] (Mcmap.cc-[Zyin?示窗MOD][1.7.10].jar) 
	UCHIJAAAAAAA	recipehandler{1.7.10} [NoMoreRecipeConflict] (mcmap.cc-[不再有合成?突MOD][1.7.10].jar) 
	UCHIJAAAAAAA	MemoryCleaner{1.0} [Memory Cleaner] (Mcmap.cc-[?存清理MOD][1.7.10].jar) 
	UCHIJAAAAAAA	worldedit{6.0-beta-01} [WorldEdit] (Mcmap.cc-[?世神MOD][1.7.10].jar) 
	UCHIJAAAAAAA	dualhotbar{1.3} [Dual Hotbar] (Mcmap.cc-[?重快捷?][1.7.10].jar) 
	UCHIJAAAAAAA	flammpfeil.slashblade{mc1.7.10-r41} [SlashBlade] (Mcmap.cc-[拔刀?MOD][1.7.10].jar) 
	UCHIJAAAAAAA	horn_plenty{1.0.0} [Horn 'o' Plenty] (Mcmap.cc-[?限食物MOD?化版][1.7.10].jar) 
	UCHIJAAAAAAA	MoreInventoryMod{2.2.9} [MoreInventoryMod] (mcmap.cc-[更多?存器具MOD][1.7.10].jar) 
	UCHIJAAAAAAA	mobends{0.20.1} [Mo' Bends] (Mcmap.cc-[更多?曲?作MOD][1.7.10].jar) 
	UCHIJAAAAAAA	plantmegapack{4.33} [Plant Mega Pack] (mcmap.cc-[更多植物MOD][1.7.10].jar) 
	UCHIJAAAAAAA	betterbuilderswands{0.6.0} [Better Builder's Wands] (mcmap.cc-[更好的建筑魔杖MOD][1.7.x].jar) 
	UCHIJAAAAAAA	hearts{1.0} [Hearts] (mcmap.cc-[水晶之心MOD][1.7.x].zip) 
	UCHIJAAAAAAA	shipwrecks_winslow{1.6.2} [Shipwrecks!] (mcmap.cc-[沉船世界MOD][1.7.10].jar) 
	UCHIJAAAAAAA	SpecialArmor{1.7.10} [TeeLuk's SpecialArmor] (Mcmap.cc-[特殊??MOD]-1.7.10.jar) 
	UCHIJAAAAAAA	cuchaz.powerTools{1.7.10-1.3} [Power Tools] (mcmap.cc-[?能工具MOD][1.7.x].jar) 
	UCHIJAAAAAAA	InfernalMobs{1.5.4} [Infernal Mobs] (mcmap.cc-[稀有精英怪MOD][1.7.10].jar) 
	UCHIJAAAAAAA	Neat{GRADLE:VERSION-GRADLE:BUILD} [Neat] (Mcmap.cc-[?洁血?MOD][1.7.10].jar) 
	UCHIJAAAAAAA	aimbow-mod{0.1.0} [AimBow] (Mcmap.cc-[?助瞄准MOD][1.7.2-1.7.10].jar) 
	UCHIJAAAAAAA	UnicodeFontFixer{1.1.9-mc1.7.10} [UnicodeFontFixer] (Mcmap.cc-[通用字体修复MOD][1.7.10].jar) 
	UCHIJAAAAAAA	MapWriter{2.1.2} [MapWriter] (Opis-1.2.5_1.7.10.jar) 
	UCHIJAAAAAAA	Opis{1.2.5} [Opis] (Opis-1.2.5_1.7.10.jar) 
	UCHIJAAAAAAA	ProjectE{1.7.10-PE1.10.0} [ProjectE] (ProjectE-1.7.10-PE1.10.0.jar) 
	UCHIJAAAAAAA	MrTJPCoreMod{1.1.0.33} [MrTJPCore] (MrTJPCore-1.7.10-1.1.0.33-universal.jar) 
	UCHIJAAAAAAA	ProjRed|Core{4.7.0pre12.95} [ProjectRed Core] (ProjectRed-1.7.10-4.7.0pre12.95-Base.jar) 
	UCHIJAAAAAAA	ProjRed|Transmission{4.7.0pre12.95} [ProjectRed Transmission] (ProjectRed-1.7.10-4.7.0pre12.95-Integration.jar) 
	UCHIJAAAAAAA	ProjRed|Exploration{4.7.0pre12.95} [ProjectRed Exploration] (ProjectRed-1.7.10-4.7.0pre12.95-World.jar) 
	UCHIJAAAAAAA	ProjRed|Compatibility{4.7.0pre12.95} [ProjectRed Compatibility] (ProjectRed-1.7.10-4.7.0pre12.95-Compat.jar) 
	UCHIJAAAAAAA	ProjRed|Integration{4.7.0pre12.95} [ProjectRed Integration] (ProjectRed-1.7.10-4.7.0pre12.95-Integration.jar) 
	UCHIJAAAAAAA	ProjRed|Fabrication{4.7.0pre12.95} [ProjectRed Fabrication] (ProjectRed-1.7.10-4.7.0pre12.95-Fabrication.jar) 
	UCHIJAAAAAAA	ProjRed|Illumination{4.7.0pre12.95} [ProjectRed Illumination] (ProjectRed-1.7.10-4.7.0pre12.95-Lighting.jar) 
	UCHIJAAAAAAA	endercore{1.7.10-0.2.0.36_beta} [EnderCore] (安德EnderCore-1.7.10-0.2.0.36_beta.jar) 
	UCHIJAAAAAAA	EnderIO{1.7.10-2.3.0.429_beta} [Ender IO] (安德EnderIO-1.7.10-2.3.0.429_beta.jar) 
	UCHIJAAAAAAA	simplyjetpacks{1.5.3} [Simply Jetpacks] (TEorIOorBC附加SimplyJetpacks-MC1.7.10-1.5.3.jar) 
	UCHIJAAAAAAA	ThermalDynamics{1.7.10R1.2.0} [Thermal Dynamics] (TE副ThermalDynamics-[1.7.10]1.2.0-171.jar) 
	UCHIJAAAAAAA	TF2Dispenser{1.7.10} [TF2 Dispenser] (TF2Dispenser-1.7.10.jar) 
	UCHIJAAAAAAA	TF2Sentry{1.7.10} [TF2 Sentry] (TF2Sentry-1.7.10.jar) 
	UCHIJAAAAAAA	TF2TeamAddon{1.7.10} [TF2 TeamAddon] (TF2TeamAddon-1.7.10.jar) 
	UCHIJAAAAAAA	TF2Teleporter{1.7.10} [TF2 Teleporter] (TF2Teleporter-1.7.10.jar) 
	UCHIJAAAAAAA	craftguide{1.6.8.1} [CraftGuide] (▽1.7.10 G鍵合成mcmap.cc▼CraftGuide-1.6.8.1.zip) 
	UCHIJAAAAAAA	enhancermod{1.8.6} [Vanilla Enhancer Mod] (《1.7.10》增?的原版MOD.jar) 
	UCHIJAAAAAAA	ForgottenNature{1.6.7} [Forgotten Nature] (《1.7.10》更多?MOD.jar) 
	UCHIJAAAAAAA	DamageIndicatorsMod{3.2.0} [Damage Indicators] (【1.7.10?害与血量?示mcmap.cc】DamageIndicators  v3.2.0.jar) 
	UCHIJAAAAAAA	bspkrsCore{6.12} [bspkrsCore] ([1.7.10]bspkrsCore-universal-6.12.jar) 
	UCHIJAAAAAAA	StatusEffectHUD{1.26} [StatusEffectHUD] (【1.7.10???示本体mcmap.cc】StatusEffectHUD-client-1.26.jar) 
	UCHIJAAAAAAA	koresample{1.7.10-1.2.5} [Kore Sample] (古樹KoreSample-1.7.10-1.2.5.jar) 
	UCHIJAAAAAAA	dendrology{1.7.10-1.3.1} [Ancient Trees] (古樹AncientTrees-1.7.10-1.3.1.jar) 
	UCHIJAAAAAAA	StevesFactoryManager{A93} [Steve's Factory Manager] (史帝夫StevesFactoryManagerA93.jar) 
	UCHIJAAAAAAA	EnhancedInventories{1.7.10-1.0.13} [Enhanced Inventories] (存物增強ism-5.0.0.jar) 
	UCHIJAAAAAAA	ShetiPhianCore{3.0.0} [ShetiPhian-Core] (安德ShetiPhianCore-1.7.10-3.0.0.jar) 
	UCHIJAAAAAAA	EnderTanks{rev16-beta1} [EnderTanks] (安德EnderTanks-rev16-beta1.jar) 
	UCHIJAAAAAAA	enderutilities{0.5.3} [Ender Utilities] (安德enderutilities-1.7.10-0.5.3.jar) 
	UCHIJAAAAAAA	EnderStorage{1.4.7.37} [EnderStorage] (安德儲存EnderStorage-1.7.10-1.4.7.37-universal.jar) 
	UCHIJAAAAAAA	AdvancedSolarPanel{1.7.10-3.5.1} [Advanced Solar Panels] (工業附加AdvancedSolarPanel-1.7.10-3.5.1.jar) 
	UCHIJAAAAAAA	GraviSuite{1.7.10-2.0.3} [Graviation Suite] (工業附加GraviSuite-1.7.10-2.0.3.jar) 
	UCHIJAAAAAAA	inventorytweaks{1.58-147-645ca10} [Inventory Tweaks] (我的世界Mod-[1.7.1 R瑩淕燴].jar) 
	UCHIJAAAAAAA	IronChest{6.0.62.742} [Iron Chest] (更多相子-Iron Chests.jar) 
	UCHIJAAAAAAA	MoreEnchants{1.3.0} [MoreEnchants] (更多附魔-MoreEnchants-1.3.1.jar) 
	UCHIJAAAAAAA	hud{1.1a} [Better HUD] (更好的HUD-Better HUD-1.1a.zip) 
	UCHIJAAAAAAA	eplus{3.0.2-d} [Enchanting Plus] (更好的附魔-EnchantingPlus-3.0.2-d.jar) 
	UCHIJAAAAAAA	bookshelf{1.0.4.187} [Bookshelf] (更好附魔前置-Bookshelf-1.0.4.187.jar) 
	UCHIJAAAAAAA	millenaire{6.0.0} [Mill矇naire] (村莊-millenaire-6.0.0.jar) 
	UCHIJAAAAAAA	ThaumcraftMobAspects{1.7.2-2A} [Thaumcraft Mob Aspects] (神秘魔法附加ThaumcraftMobAspects-1.7.2-2A.jar) 
	UCHIJAAAAAAA	MutantCreatures{1.4.8} [Mutant Creatures] (突變生物MutantCreatures-1.7.10-1.4.8-CN.jar) 
	UCHIJAAAAAAA	levels{r2.3.0} [Levels] (等級系統-Levels-r2.3.0.jar) 
	UCHIJAAAAAAA	ParticleMan{v1.0} [Particle Man] (粒子手套-ParticleMan-1.4.2.jar) 
	UCHIJAAAAAAA	BuildMod{v1.0} [Build Mod] (粒子手套前置-CoroUtil-1.1.jar) 
	UCHIJAAAAAAA	CoroAI{v1.0} [CoroAI] (粒子手套前置-CoroUtil-1.1.jar) 
	UCHIJAAAAAAA	ExtendedRenderer{v1.0} [Extended Renderer] (粒子手套前置-CoroUtil-1.1.jar) 
	UCHIJAAAAAAA	ConfigMod{v1.0} [Extended Mod Config] (粒子手套前置-CoroUtil-1.1.jar) 
	UCHIJAAAAAAA	JABBA{1.2.2} [JABBA] (複合存量Jabba-1.2.2_1.7.10.jar) 
	UCHIJAAAAAAA	WailaHarvestability{1.1.6} [Waila Harvestability] (顯示方塊附加WailaHarvestability-mc1.7.10-1.1.6.jar) 
	UCHIJAAAAAAA	wawla{1.3.1} [What Are We Looking At] (顯示方塊附加Wawla-1.0.5.120.jar) 
	UCHIJAAAAAAA	McMultipart{1.2.0.345} [Minecraft Multipart Plugin] (ForgeMultipart-1.7.10-1.2.0.345-universal.jar) 
	UCHIJAAAAAAA	ForgeRelocation{0.0.1.4} [ForgeRelocation] (ForgeRelocation-1.7.10-0.0.1.4-universal.jar) 
	UCHIJAAAAAAA	MCFrames{1.0} [MCFrames] (ForgeRelocation-1.7.10-0.0.1.4-universal.jar) 
	UCHIJAAAAAAA	RelocationFMP{0.0.1.2} [RelocationFMP] (ForgeRelocationFMP-1.7.10-0.0.1.2-universal.jar) 
	UCHIJAAAAAAA	denseores{1.0} [Dense Ores] ([Secretmine.net]-《1.7.10》密集?石MOD.jar) 
	UCHIJAAAAAAA	technom{0.12.4} [Technomancy] (mcmap.cc-[量子魔法MOD][1.7.10].jar) 
	UCHIJAAAAAAA	ForgeMicroblock{1.2.0.345} [Forge Microblocks] (ForgeMultipart-1.7.10-1.2.0.345-universal.jar) 
	CoFHCore: -[1.7.10]3.1.3-327
	ThermalFoundation: -[1.7.10]1.2.5-115
	ThermalExpansion: -[1.7.10]4.1.4-247
	AE2 Version: beta rv3-beta-6 for Forge 10.13.4.1448
	RedstoneArsenal: -[1.7.10]1.1.2-92
	Mantle Environment: Environment healthy.
	TConstruct Environment: Environment healthy.
	ThermalDynamics: -[1.7.10]1.2.0-171
	EnderIO: Found the following problem(s) with your installation:
                  * The RF API that is being used (1.7.10R1.3.1 from <unknown>) differes from that that is reported as being loaded (1.7.10R1.0.2 from forestry_1.7.10-4.2.15.63.jar).
                    It is a supported version, but that difference may lead to problems.
                  * Our API got loaded from 安德EnderIO-1.7.10-2.3.0.429_beta.jar. That's unexpected.
                  * Our API got loaded from 安德EnderIO-1.7.10-2.3.0.429_beta.jar. That's unexpected.
                  * Our API got loaded from 安德EnderIO-1.7.10-2.3.0.429_beta.jar. That's unexpected.
                  * Our API got loaded from 安德EnderIO-1.7.10-2.3.0.429_beta.jar. That's unexpected.
                 This may have caused the error. Try reproducing the crash WITHOUT this/these mod(s) before reporting it.
	AE2 Integration: IC2:ON, RotaryCraft:OFF, RC:ON, BuildCraftCore:ON, BuildCraftTransport:ON, BuildCraftBuilder:ON, RF:ON, RFItem:ON, MFR:OFF, DSU:ON, FZ:ON, FMP:ON, RB:OFF, CLApi:OFF, Waila:ON, InvTweaks:ON, NEI:ON, CraftGuide:ON, Mekanism:OFF, ImmibisMicroblocks:OFF, BetterStorage:OFF, OpenComputers:OFF, PneumaticCraft:OFF
	Profiler Position: N/A (disabled)
	Vec3 Pool Size: 0 (0 bytes; 0 MB) allocated, 0 (0 bytes; 0 MB) used
	Player Count: 0 / 8; []
	Type: Integrated Server (map_client.txt)
	Is Modded: Definitely; Client brand changed to 'fml,forge'
[17:15:39] [Client thread/INFO] [STDOUT]: [net.minecraft.client.Minecraft:func_71377_b:354]: #@!@# Game crashed! Crash report saved to: #@!@# C:\Users\Chiba\AppData\Roaming\.minecraft\crash-reports\crash-2016-09-11_17.15.39-server.txt
