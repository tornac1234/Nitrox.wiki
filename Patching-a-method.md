### <ins>Objectives</ins>
- Learn how to find and cancel a base game method
- Learn the different patching possibilities
### <ins>Pre-requesites</ins>
- dnSpy [(Guide to install)](https://github.com/SubnauticaNitrox/Nitrox/wiki/Setting-up-a-development-environment-for-Nitrox#debugging-subnautica) or any assembly editor

# Getting Started
First of all you want to know what code you're willing to change. For that, you want to look into the game code thanks to any assembly editor like dnSpy.<br>

- In my case, I found interesting to patch the ``OnTriggerEnter`` method from the ``SignalPing`` class.<br>
  My final goal will be to send an event to the server when this method happens.<br>
- To do so, I'll create a new class in the NitroxPatcher project, under ``Patches/Dynamic``, which I'll call ``SignalPing_OnTriggerEnter_Patch``<br>
**NB 1:** The naming convention is ``<Class>_<Method>_Patch``<br>
**NB 2:** Dynamic patches are applied once the player has loaded into the world. Persistent patches are applied on game launch. For most of the cases, you will want to make a dynamic patch.