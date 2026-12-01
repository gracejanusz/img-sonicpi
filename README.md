# img2sonic — wheresthedj?

*an autonomous dj set, developed through an algorithm i created to transform images into sound.*

## why i made this

in a world of autonomous cars, ai agents, and less human intervention, now more than ever, i seek connection.

i have been dj-ing on fm radio and for my friends, or even just for my notes app, for over two years now. oftentimes though, i am alone. weekly, wednesdays at 7pm chicago time to be exact, i give myself time to just spin. to hide in the attic of a decades-old building, blasting techno music. my music is not just for me though. it plays on 88.5 fm, to unnamed listeners that will likely never call in.

no one can take that hour from me. and yet, when 8pm hits, i go back to studying: coding vr simulations, editing creative website installations, or desperately memorizing the proof of rabin's encryption scheme.

about three years ago, i stumbled upon an application called sonic pi, a coding ide meant for live-coding djs. i was fascinated. i would sit and play with it for hours on end. i got a midi keyboard and created atmospheres that stay lost in the computerverse to this day.

now, three years later, i wanted to bring the technologies i have learned together with the tools of my past, and see what happens when i step away from the decks and let my images take over. this is that set: an autonomous dj, built from an algorithm i wrote to turn pictures into sound.

## What this project is about

Every picture already has a sound in it. We just don't usually listen for it.

img2sonic is an experiment in translation: it takes still images — photographs, memories, textures, screenshots — and plays them back as music. Not as a gimmick where every pixel becomes a beep, but as an attempt to answer a quieter question: *what does this image feel like, and how would that feeling sound?*

The project starts from the idea that seeing and hearing aren't as separate as we treat them. We already talk about "warm" colours and "cold" chords, "sharp" sounds and "soft" light, a "dark" key. img2sonic takes those everyday crossovers seriously and builds them into a system:

- **Colour becomes emotion.** Blue reads as calm and melancholy, so it pulls the music toward a minor key and slower pads. Yellow is optimism, so it brightens into major. Purple drifts into dorian mystery. The colour table is deliberately editable, because how a colour feels is personal and not universal.
- **Lines become rhythm.** A crisp, high-contrast image has edges, and edges are percussive. A blurred, soft-focus image has none, so it dissolves into drones and reverb. How sharply something is seen decides how hard it hits.
- **Light becomes register.** Dark images sit low and muffled, bright images open up and rise.
- **Shape becomes melody.** The image is read left to right like a score, and where the detail sits in each slice sets the pitch. The melody is the image's skyline.

## Why images, and why these images

The source images aren't random test data. They're a childhood photo, a night sky, a record library, a cicada, snow, a scream caught in motion blur, a glitch texture, a hearing test (an audiogram). Together they are a kind of visual diary. Turning them into sound asks what a memory would sound like if you could put it on a turntable.

That's where the title comes from. In a normal DJ set a person chooses every track and every transition. Here the **images are the DJ**. Each picture decides its own key, tempo and groove, and the program's job is only to let them hand off to each other gracefully: the old melody fades out, the new one fades in, then the hats, snare and kick switch over one at a time until the new scene has fully arrived. The human part is choosing which pictures and in what order. In other words, curating a feeling rather than composing one note by note.

To make that possible, every scene in a set is moved onto the same seven notes. Each image keeps its own mode and character, but they all share one harmonic home, so a melancholy blue photo and an earthy brown one can overlap without clashing. The point is continuity: separate moments that turn out to belong to the same song.

## What it's for

- **A way of listening to pictures.** It's a tool for noticing. You find out that a photo you thought was happy is actually sitting in a minor key, or that a blurry memory has no beat at all.
- **A bridge between visual art and live coding.** The output is real, readable [Sonic Pi](https://sonic-pi.net) code, not a sealed audio file. Every scene is a small function with its settings visible, so you can open it, tweak it and perform it live. The image gives you a starting point and you're still free to play.
- **An argument that generative doesn't mean random.** Every musical choice traces back to something you can point at in the picture. The randomness that is there (drum variation, small melodic movement) works inside rules the image set.

## In practice

```bash
pip install -r requirements.txt

python img2sonic.py photo.jpg                     # -> output/scene_photo.rb
python img2sonic.py a.jpg b.jpg c.jpg             # one scene each + output/set.rb
python img2sonic.py img:/* --bars 16 --bpm 84     # a full live set from a folder
```

Open the generated `.rb` file in Sonic Pi and press Run. `output/set.rb` is the full ten-image set (about eight minutes at 84 bpm), and `output/REcorded set.wav` is a recording of it.

To make the music feel like *your* images, edit the `COLOURS` table at the top of `img2sonic.py`. It holds the colour-to-feeling mapping, and changing it is the most direct way to put your own synesthesia into the system.
