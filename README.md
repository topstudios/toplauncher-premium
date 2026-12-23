# TopLauncher Premium

An independent Windows launcher for Minecraft: Java Edition, made by TopStudios.

**NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**

[Español](#español)

> **Status:** not released yet. Sign-in needs Mojang's approval of our application ID, so there is no download for now.

## Who can use it

Only players who own Minecraft: Java Edition. You must sign in with your Microsoft account before you can download an
instance or start the game. There is no offline mode, and you cannot type a username.

## What it does

- Installs and starts Minecraft: Java Edition, with Vanilla, Forge, Fabric or NeoForge.
- Keeps each instance in its own folder.
- Offers two TopStudios instances: The Last Of Topia and PvP.
- Lets you choose a skin to use in compatible instances.
- Can show your activity on Discord. You can turn this off in Settings.

It does not include, sell or unlock capes. It does not include cheats.

## How sign-in works

1. The launcher opens Microsoft's sign-in page in your browser. It uses the OAuth authorization code flow with PKCE. You
   only type your password on Microsoft's page, and the launcher never sees it.
2. Microsoft returns you to the launcher through `http://localhost:8765`, on your own computer.
3. The launcher gets an Xbox token and exchanges it for a Minecraft session.
4. It checks that your account has a Java Edition license and a Minecraft profile. If either check fails, you cannot play.

Application (client) ID: `b7e185a2-c7e5-4acc-8be2-f9fd01c00aea`

## Your data

- Microsoft and Minecraft tokens stay in memory and are discarded when you close the launcher. The launcher removes your
  Minecraft token from the game log it saves.
- When you sign in, your public Minecraft username and UUID are saved in TopCuentas, the TopStudios account system. This
  stops other people from using your username there. TopCuentas never receives your Microsoft or Minecraft tokens. It asks
  Mojang to confirm who you are, as a Minecraft server does when you join.
- To have your username and UUID removed, write to the contact address below.

## Other TopStudios launcher

TopStudios also has a separate launcher called TopLauncher, which allows offline usernames. TopLauncher Premium is a
different application, has no offline mode, and keeps its data in a different folder.

## Contact

topstudiosmc@gmail.com

---

## Español

Launcher independiente de Windows para Minecraft: Java Edition, hecho por TopStudios.

**NO ES UN PRODUCTO OFICIAL DE MINECRAFT. NO ESTÁ APROBADO POR MOJANG NI MICROSOFT, NI ASOCIADO CON ELLOS.**

> **Estado:** aún no se ha publicado. El inicio de sesión necesita que Mojang apruebe nuestro ID de aplicación, así que
> por ahora no hay descarga.

- **Solo para quienes tienen Minecraft: Java Edition.** Hay que entrar con Microsoft para descargar instancias o jugar.
  No hay modo sin conexión ni se puede escribir un nick.
- **Tu contraseña** solo se escribe en la página de Microsoft. El launcher nunca la ve.
- **Tus tokens** se quedan en memoria y se descartan al cerrar el launcher.
- **Tu nick y tu UUID**, que son públicos, se guardan en TopCuentas para que nadie más use tu nick allí. Puedes pedir que
  se borren escribiendo a topstudiosmc@gmail.com.
- **No incluye, vende ni desbloquea capas**, y no incluye trampas.
- **TopLauncher es otro launcher de TopStudios** que sí permite nicks sin conexión. TopLauncher Premium es una aplicación
  distinta y guarda sus datos en otra carpeta.
