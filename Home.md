Why did I decide to write this? Well, when [searching for existing crates](https://crates.io/search?q=windows%20audio) before creating this one, I found the following:

## [`wavy`](https://crates.io/crates/wavy) (0.4.0)

This is the first one I found, but the crates.io page greeted me with the following:

> Planned Platforms
>
> * Windows

No Windows support. I thought to myself, maybe if I can pull this off I could contribute to that library? But I took a quick look at the library and wasn't ready to integrate my solution yet, which I was in the middle of understanding, so I didn't. But I kept working on my implementation.

## [`audir`](https://crates.io/crates/audir) (0.1.0)

The crates.io page has a really long code snippet to do something as simple as playing some audio, and even then it's just a sine wave, not an arbitrary file. I couldn't find examples in the documentation, and all in all it felt pretty complex.

## [`rusty_audio`](https://crates.io/crates/rusty_audio) (1.1.4)

Seems a bit weird, quoting the documentation:

> ```rust
> audio.add("startup", "audio_subsystem_initialized.mp3");
> audio.play("startup"); // Execution continues while playback occurs in another thread.
> ```
>
> "If you forgot to load the clip first, this will crash."

That's not very inspiring! Neither add nor play return results, so it's hard to know if it failed.

Upon further inspection this seems to be a very thin layer over `rodio`, which for some reason (despite its many downloads) didn't show up during my first. Probably because I searched for "windows audio" and `rodio`'s description does not mention Windows.

## [`rodio`](https://crates.io/crates/rodio) (0.12.0)

crates.io claims version 0.12.0 is 7.14 MB in size! It can play a lot of formats and in more operative systems, but wow, that's a heavy dependency. Underneath it uses `cpal`.

## [`cpal`](https://crates.io/crates/cpal) (0.12.1)

Looks pretty complete, small in size, and supports a lot of platforms. Alas, I didn't find it when I needed it, and now mine is already written.

---

So in conclusion, I think this library has its place in the ecosystem. It's extremely simple with little dependencies and works exclusively on Windows. It also has a name that makes it easy to find unlike the others ;)

