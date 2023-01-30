### Welcome!

if you want to find a particle name for a champion, look at the file "CharScript<Champion>.preload" 
it is located in
 "<!YourPATH>\League-of-Legends-4-20\RADS\solutions\lol_game_client_sln\releases\0.0.1.68\deploy\DATA\Characters\<Champ>\CharScript<Champ>.preload"

You can also search for them in 
<!YourPATH>\League-of-Legends-4-20\RADS\solutions\lol_game_client_sln\releases\0.0.1.68\deploy\DATA\Characters\<Champ>\"

To load a particle we use:
`AddParticle(owner, null, "viktor_base_w_aug_red", spellPos, lifetime: 4.0f);` for example.

We can use this method in the:
`public void OnSpellPostCast(Spell spell)` event.