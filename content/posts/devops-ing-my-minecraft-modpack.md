+++
title = "DevOps-ing my Minecraft modpack"
draft = true
date = 2026-12-18
[taxonomies]
tags = ["games", "modding", "development"]
+++

Every friend group has that one person that organizes the hang-outs, or, in the case of gaming, the coop days, picks
the games, or hosts the server. Or, in the case of extremely moddable titles like Minecraft, picks or even builds the
modpack! I am that friend for my friend group, mostly because no one else usually takes the mantle. Maybe that's why I
started DMing D&D...? But I digress.

Recently, I had an idea: bring a lot of different friend groups together in a bigger-than-usual Minecraft server. I had
just recently played [Big Walk](https://bigwalk.game/) with my closest friend group, and the feeling it evoked left me
wanting more. Couple that with some nostalgia, and I wanted to build a custom pack, something to evoke that feeling of
awe and discovery of the old times, while giving the people playing the feeling of community, of meeting new friend
groups, in a weird way, it's like rebuilding one of the [forums of old](https://xkcd.com/3338/), but in a game!

Since I'm into the techy things, of course I had to overcomplicate it.

## Distributing a modpack

If you have ever shared a custom Minecraft modpack with a few friends, I know exactly what you did: you zipped up the
folder and sent it to them. This mostly works for a small friend group. Some problems arise, always:

- You want to add or remove a mod, so you re-zip and send it again.
- You are probably using a loader, so someone asks for the instructions on how to import it again.
- Someone else had changed a bunch of settings, so your zip just overwrote everything, and made them sad. :(
- You try to avoid the above, so you instead just tell people to add the new mod manually. A new friend wants to join,
  so now you either tell them to download the initial zip and then patch, or there you go making a new zip.
- Did I mention these files are hundreds of MiBs, sometimes more? Sharing them tends to be slightly inconvenient.
- And maybe you ran into something broken, or just a recipe you want to change, so there you are tinkering with
  CraftTweaker or KubeJS, or adding resource packs and telling your friends to enable them.
- What's the server address by the way?
- Why should I download Java 25 and set these weird parameters? Help! Techy friend, do tech support!

You get the point.

None of these are particularly painful if your friend group is small, it won't happen that frequently and word of mouth
will reach everyone soon enough. But that is not my goal. I want a server for friends-of-friends, I'm hoping to have
**ten, fifteen, twenty** people join. Maybe more! That's... Not a viable way to distribute a pack anymore. Not a way
that would allow me to keep my sanity, at least.

Introducing the solution: **[packwiz](https://packwiz.infra.link/)**.

packwiz is a small command line tool that is commonly used by more professional pack makers. It reads an index and pack
files from a standard HTTP endpoint, and then uses that information to download the mods from platforms like CurseForge
and Modrinth. It also provides a very convenient way to track things in git, since it generates `.pw.toml` files for the
mods instead of downloading the binaries. Here is an example of what one of those might look like:

```toml
name = "Sodium"
filename = "sodium-neoforge-0.8.13+mc1.21.1.jar"
side = "client"

[download]
url = "https://cdn.modrinth.com/data/AANobbMI/versions/uMOpc5uV/sodium-neoforge-0.8.13%2Bmc1.21.1.jar"
hash-format = "sha512"
hash = "abc123whateveritsjustareallylonghashyoudontcaredoyou890"

[update]
[update.modrinth]
mod-id = "AANobbMI"
version = "uMOpc5uV"
``` 

And it can also track arbitrary files like configs, KubeJS scripts, resource packs, shaders, and more!

If you are a developer and familiar with the Minecraft modding scene, you probably just said: "huh, neat!" I'll talk
more about its features as we go. But for now, just know it solves a major problem: _distribution_.

After finishing your pack, you bundle and upload these files to any web server, and add to the instance a tiny bootstrap
jar file, and run it like so: `java -jar packwiz-installer-bootstrap.jar https://example.com/pack.toml`. Done! The tool
downloads and sets up everything automatically right before the game starts, and you are off! Update the pack? Tool
checks for updates and downloads them too! Super simple and convenient.

And now we start talking about the problems.

## Overlays: making the pack accessible

Not everybody has the same PC. Some have potato computers. Some like to play while they travel on laptops with
integrated GPUs. Some try to game on Macs (I'm so sorry). It was something I ran into before, and every single example
I just gave was going to happen here.

So, I had a problem: I can't ship the same pack to everyone. Some folks have beastly PCs, and would love to have all the
eye candy mods, with max settings, and everything else. Others might struggle to keep 60 FPS on a heavily modded
environment. But packwiz has no support for this, so I'd have to build two entirely different packs. Obviously that's
not happening.

For those of you that don't know, I am a DevOps Engineer / SRE / Platform Engineer (different day, different hat, same
skills). In my world, it's very common for tooling to have a lot of "values" for each "environment". Using Kubernetes as
an example:
- Helm can read multiple values files and merge them, so you may have `helm -f values-common.yaml -f values-prod.yaml`.
- Kustomize has overlays, so you may store `overlays/prod` and `overlays/dev`.

So, I just built an overlay system myself! And it's not too complicated when you think about it, here's the idea:

```
pack
├── config
├── index.toml
├── mods
├── overlays
│   ├── dev
│   │   ├── config
│   │   ├── index.toml
│   │   ├── mods
│   │   └── pack.toml -> ../../pack.toml
│   └── full
│       ├── config
│       ├── index.toml
│       ├── mods
│       └── pack.toml -> ../../pack.toml
├── pack.sh  # <- The magic lives here
└── pack.toml
```

The root folder contains the base mods and configs, the bare minimum necessary for the pack to function. For this
reason, from now on I'll call it "lite".

Each overlay simply contains additions:
- The dev overlay may contain only mods that I use during development, such as
  [ProbeJS](https://github.com/Prunoideae/ProbeJS).
- The full overlay may contain client side mods that are unnecessary, for example an extra particle effects mod.
- The "lite" configuration can ship with conservative settings, for example a low render distance, and then be
  overridden by a configuration file from the "full" overlay.

Making it work is just a few lines of shell in that `pack.sh`. Something like this:

```shell
build() {
	rm -rf dist
	mkdir -p dist
	# In hindsight, keeping "lite" at the root causes a lot of problems and I wouldn't do it this way if I started over,
	# but here we'll abstract it away and simplify
	cp -r pack.toml index.toml mods/ config/ dist/
	for overlay in "$@"; do
	  ( cd "overlays/$overlay" && cp -rf mods/ config/ ../../dist/ )
	done

	( cd dist && packwiz refresh )
}

cmd=${1:-empty}
if [ $# -gt 0 ]; then
    shift
fi

case "$cmd" in
  build)
    build "$@"
    ;;

  *)
    help
    exit 1
esac
```

The real code is more complicated, but this is enough to illustrate. And no, I won't do a Makefile, I hate makefiles, so
a case statement it is!

You already got the idea, and that's the beauty of it, I barely have to explain it. You run it like this:
`./pack.sh build full dev` and you have yourself a dev environment. Omit that "dev" and you have the full pack, and keep
just the "build" and you have lite!

This completely solves the problem of multiple versions of the pack, but of course it creates its own issues.

## Preserving personal settings

When shipping a modpack, authors usually are very careful about which configs they ship. For server side and common
mods, these are usually overridden and set in a way the authors designed. But for client side mods, like
[Drink and Stretch](https://modrinth.com/mod/drink-and-stretch) (which is a great mod and you should totally use it,
_\*wink wink nudge nudge\*_), you don't want to include their config files to allow your players to adjust as they wish.

But what if you want to ship some defaults, for convenience? KubeJS, for example, allows you to create a 
`defaultoptions.txt` that is only used as a template for the base Minecraft `options.txt`, meaning you can provide some
sane defaults like keybinds to your players. In my case, I can also provide graphics settings that are different
between the lite and full variants!

But what about other configs? Thankfully, packwiz has us covered. In its `index.toml`, simply add a preserve flag:
```toml
[[files]]
file = "config/subtle_effects/items.toml"
hash = "1a2b3canotherhas4d5e6f"
preserve = true
```

If that file doesn't exist, packwiz will download it and place it in its new home! But if it does, it does nothing.
This solves that exact problem, neat!

### Indexes shouldn't hold manual data

Unfortunately, the way packwiz handles that particular problem cost me. The index file is mostly auto generated, except
for that `preserve` flag. I suspect it was a "natural" place to put it, since regular files don't get their own
`name.pw.toml` like mods. And, to packwiz's credit, it does maintain that flag properly as you run `refresh` commands,
so the tool works out of the box.

However, for my use case, that causes problems. Whenever you copy over an overlay on top of the base, the easiest thing
to do is just regenerate the index. Keeping track of an index per overlay is semi-viable, and not a bad idea since it
sort of works like a lockfile, but merging the result would be extremely difficult without reimplementing half the logic
of packwiz. This means those **preserve flags are completely lost before distribution, and silently if you don't pay
attention.**

As such, I needed a separate way to track which files are preserved. My solution was... Hacky, let's use that word. But,
simple and effective. We simply keep a `preserve.txt` file:

```
config/smoothswapping.json
config/sodium-options.json
config/solonion-client.json
```

One file per line. Beautiful, you can also just keep a `preserve.txt` for each overlay, and to merge them all you have
to do is `cat preserve.txt overlays/<name>/preserve.txt`.

A bit of extra logic in `pack.sh` to handle it...

```shell
sync_preserve() {
	local file
	sed -i '/^preserve = true$/d' dist/index.toml
	# Overlays may list the same file twice, and some have no list at all
	cat "$@" 2>/dev/null | sort -u | while read -r file; do
		sed -i "s|^file = \"$file\"$|&\npreserve = true|" dist/index.toml
	done
}

build() {
	# ... same as before, up to the refresh ...

	local lists=(preserve.txt)
	for overlay in "$@"; do
		lists+=("overlays/$overlay/preserve.txt")
	done
	sync_preserve "${lists[@]}"

	# pack.toml stores the index hash, so refresh again after touching it
	( cd dist && packwiz refresh )
}
```

And done, preserved flags are preserved at the correct preservation moment.

## Shipping the Pack

Hosting the packwiz files is easy, about 5 minutes of work in a GHA workflow, deploying to GitHub Pages and you are
done. Maybe you'd rather deploy to GitLab Pages, or Cloudflare Pages, or \<insert vendor name> Pages, it all works.

But that still does not make setup simple! Even if we do that, our players would still have to:
- Install a launcher
- Install the correct Java version (there's details here)
- Import some base zip
- Download packwiz's bootstrap jar, and place it in the minecraft folder
- Configure some kind of pre-run command to launch that jar

Oof, ok, feels like we traded one problem for another.

But I wouldn't be a good DevOps if I didn't try to solve that problem too, would I?

We can solve most of this by using Prism Launcher and being smart about it. You may be asking: "what if I want to use
another launcher?" and that has an easy answer: "no, you don't, and if you really did, build your own pack you
overstretched potato".

Here's how we do it, in small steps.

### Importing the instance

Prism lets you export instances as zips, and this is what I've been mostly referencing above. You can then import these
zips and Prism adopts the instance for you (other launchers have similar mechanisms, and Prism can even export in their
formats). The issue is that these files contain almost everything you normally have in your Minecraft folder, including
all the pre-downloaded mods, configs, etc. You already read about this problem at the beginning of this "rant".

But, truthfully, Prism does not need any of that. For Prism to import an instance, the zip only needs two files:
- `instance.cfg`: this contains things like the name, JVM Args, and other user settings you can edit on the interface.
- `mmc-pack.json`: this contains Prism's "components", basically information about which Minecraft version you run, what
  mod loader, etc.

That is it, both files added together should land you at about 2 kB, less than a single page in your disk's storage.

This also enables other, more... Interesting things.

### Bootstrapping packwiz

Remember that bootstrap jar I talked about that packwiz uses? The one that downloads stuff? About 90 kB, which means we
can trivially just ship it in the exported zip above.

And remember that `instance.cfg` that contains user settings? Turns out, Prism lets you configure "Pre-Launch Commands",
which work _perfectly_ with packwiz. So, in that file, we add a line like this:

```ini
PreLaunchCommand=\"$INST_JAVA\" -jar packwiz-installer-bootstrap.jar https://example.com/pack.toml
```

These two together means our players don't even need to know what packwiz is! Wonderful.

### The correct Java version

We were playing Minecraft Java version 1.21.1, it's a very popular modding version at the time of writing. By default,
this version runs Java 21, and Prism will happily download that for you, transparently!

But I'm a tinkerer, so screw that. Java 25 ships a new flag: `-XX:+UseCompactObjectHeaders`. I won't go
into details, but let's just say that in heavily modded Minecraft this can save you hundreds, if not a gigabyte of RAM.
My lite variant players would certainly appreciate it. And yes, it works with Minecraft 1.21.1, flawlessly.

I can easily ship the correct args, but Prism has a "Java version check", and won't download Java 25 unless you manually
specify it. _Or won't it...?_

Recall those components that I mentioned earlier, that say which version of what you are running? Prism also uses that
information to know which version of Java to download. If we could just give Prism a gentle nudge in the right
direction, by creating a file named after its `uid`, `patches/custom.java.json`, with this content:

```json
{
    "formatVersion": 1,
    "uid": "custom.java",
    "name": "Java 25",
    "version": "1",
    "compatibleJavaMajors": [25],
    "compatibleJavaName": "java-runtime-epsilon"
}
```

and listing it as one more component in `mmc-pack.json`:

```json
{
    "cachedName": "Java 25",
    "cachedVersion": "1",
    "uid": "custom.java"
}
```

then Prism would just download the correct version! Oh wait, we just did. Java version problem solved!

#### Java Args for Minecraft

By the way, if anyone asks, if you are ever running any semi-modern version of Minecraft, you can use Java 21 or Java
25. Even older versions like 1.12 or 1.7.10 have backports that add compatibility.

Use these flags for Java 25, on top of the standard memory flags:

```shell
-XX:+UseZGC -XX:+UseCompactObjectHeaders -XX:+UseStringDeduplication
```

or these in Java 21:

```shell
-XX:+UseZGC -XX:+ZGenerational -XX:+UseStringDeduplication
```

Anything else is a placebo at best, snake oil at worst. The use cases where most of the other flags out there matter are
so niche that for the majority of players it's a complete detriment, even to those with potato PCs.

### Making it convenient

That export zip we just created? How will we ever share it? It's so big at roughly 90 kB...

Oh wait we already need a web server to host packwiz's files, so just place it there and send your players a download
link.

And we can include the default server in that file too, it's a tiny `dat` file, so people don't even have to ask what
address they are connecting to.

As a bonus, since it's so tiny, you can now create said zip in your CI pipeline, the same one that publishes to \<insert
vendor here> Pages. Yes, of course I built proper CI/CD, what kind of DevOps do you take me for?

## Results

Ok, before I share them, I must admit I lied a bit. The `pack.sh` file got a lot more complicated, but that was mostly
because I kept trying to handle extra edge cases in my local dev environment. So I ended up expanding it to handle:
- Locking in the build and dev mode, to stop me from serving stale files.
- Convenience commands to operate on each overlay.
- Most of the packwiz helpers around CI, including packaging multiple overlays at once.
- Copying being `.gitignore` aware.
- Dedicated server helper/overlay, since it's not a real overlay but just some custom logic.
- And more!

But if I wrote about all of that, this would be a 30 minute read, at least. Instead, if you are curious and want to see
what it looks like...

**[See the results here](https://github.com/Angelin01/minecraft-rapa/)**

It's not perfect, by any means, but it did the trick. Setup is now "install Prism, pick your pack variant, paste the
link in Prism's import, and you are good to go!"

Now, someone might suggest: "why not publish this pack to \<insert platform here>?" Brother! It's a tiny pack made for
a few friends. No, I'm not going through the bureaucracy. This was much more fun to build.

## Conclusions

I enjoyed building this, it was an interesting way to apply my professional day-to-day to my gaming.

Prism mostly saved the day, as it usually does. It's a damn good launcher, tiny, efficient, and it has cat. Props to the
MultiMC folks too, since Prism is a fork.

The main helper, packwiz, also shined quite a bit, but I couldn't help but feel a little disappointed by it. By no means
am I saying it's a bad tool, no, it did its job wonderfully, but it has a few problems in its design that irk me. I feel
like this is a good sign, because it gets it just close enough that I care about trying to make it perfect. I really
wish that:
- Preserve flags were not stored in the index, it's not a good place for them to live.
- The mod management commands weren't tied to the platform, and instead the tool was smart enough to "detect" it and
  choose the appropriate provider.
  - For example, you run `packwiz curseforge add <name or link>`. Surely if we know the platform by link, we could just
    say `packwiz add <link>` or `packwiz add name --platform=curseforge`.
- Dependencies were tracked, so that removing a mod also cleans up its dependencies if they are no longer needed.
- The owner had properly set up a release system for it, instead only keeping the build artifacts from CI available.
  Unfortunately, those expire, which leads to [many](https://github.com/packwiz/packwiz/issues/403)
  [issues](https://github.com/packwiz/packwiz/issues/219).
- It offered a "bundle" command or similar, so that you could immediately get the files to host instead of having to
  create your own "packwiz ignore" logic.

Some of these are easily solvable, others would probably take a major refactor. It kinda makes me want to build my own
version of "packwiz". But that won't happen today, and for now, it solves our problem, so thank you packwiz!

PS: no, the server is not public, sorry. Maybe make your own? :)
