# If the hacks doesn't work even when the hack is on.

Click Update offsets in the menu bar when you are in game (BOT practice is fine). Then everything should be ok.

![hit_update_offsets](https://user-images.githubusercontent.com/33578715/90918606-88e04000-e417-11ea-8f8d-a5bdd8f25f53.png)

# If the game crashed as soon as you inject the hack

Try following steps:

1. Access hazedumper and copy the value of dwClientState. It looks like 0x???.

   ![where_to_copy](https://user-images.githubusercontent.com/33578715/90917303-343bc580-e415-11ea-90ce-cb046a2d75e2.png)

2. Open file `C://Users/Public/Documents/Dainsleif/offsets.toml` with any editor.

   It looks something like this:

   ![offsets_looks_like](https://user-images.githubusercontent.com/33578715/90917653-dfe51580-e415-11ea-836a-6ede52b16fd1.png)

3. In the file, you will find dwClientState = ??? then paste the value copied earlier into the place represented by ???.
   
   It looks a bit weird, but no worry 👍 

   ![what_to_change](https://user-images.githubusercontent.com/33578715/90918096-abbe2480-e416-11ea-91b0-69d79dfcf59a.png)

4. Lastly, hit Update offsets in the menu bar when you are in game (BOT practice is fine).

   ![hit_update_offsets](https://user-images.githubusercontent.com/33578715/90918606-88e04000-e417-11ea-8f8d-a5bdd8f25f53.png)