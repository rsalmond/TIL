# Cool Things

## October 2026

[ledge.sh](https://github.com/ledgesh/ledge) is another one of those what-if-markdown-was-also-a-jupyter-notebook thing for SREs to document runbook processes.

[tetra analyzer](https://royfish.dev/sdr-tetra-analyzer) monitors TETRA radio traffic using an off the shelf SDR, [this accompanying blog post](https://royfish.dev/sdr-tetra-analyzer) explains what TETRA is (European radio standard for emergency services).

## September 2026

[jgrep](https://github.com/keltokhy/jgrep) is grep but the pattern is a description instead of a regex. Calls out to a decision making (rather than token producing) model called jev.

## August 2026

[Cryptomator](https://github.com/cryptomator/cryptomator) adds a seamless encryption layer between you and your cloud storage (dropbox, google drive, etc). If somebody hacks your dropbox, they can't read your shit.

## June 2026

[LockIME](https://github.com/oomol-lab/LockIME) prevents your mac from changing your keyboard layout. Surprisingly useful for anyone who types in another language, many apps like to just yank the fucking rug out from under your fingertips.

[This redditor](https://old.reddit.com/r/neuro/comments/1tyfydj/the_lack_of_a_proper_brain_map_drove_me_nuts_when/) built Brain Atlas, an [open source](https://github.com/itayinbarr/brainproject) [interactive 3d brain model](https://itayinbarr.github.io/brainproject/) for studying neuroanatomy.

---

On HN today we find [ntsc.rs](https://ntsc.rs), a video plugin that makes stuff look old and analog. [Someone in the comments writes](https://news.ycombinator.com/item?id=48428623):

> I don't think I've ever seen one of these TV emulator things implement the situation where the vertical oscillator was slightly wrong and you get the picture slowly looping up the screen.

Naturally [the reply](https://news.ycombinator.com/item?id=48429100):

> [This one does](https://github.com/LMP88959/NTSC-CRT)

Frame goes in, NTSC-ified frame comes out. The [youtube demo](https://youtu.be/ucfPRtV6--c) is pretty great. Apparently people have hooked this library [directly into their NES emulators](https://github.com/LMP88959/NTSC-CRT#emulators) for [maximum 80's experience](https://github.com/L-Spiro/BeesNES#visual-samples).

But then another commenter drops [hacktv](https://codeberg.org/fsphil/hacktv) which I didn't really understand until I clicked through to [this GUI](https://github.com/steeviebops/hacktv-gui) somebody wrote for it and looked at [the output docs](https://github.com/steeviebops/hacktv-gui/wiki/The-interface#output-tab) which make it clear that hacktv basically turns a cheap USB radio device into a UHF broadcast setup so now all I need is a [HackRF](https://greatscottgadgets.com/hackrf/one/) and a [Max Headroom mask](https://en.wikipedia.org/wiki/Max_Headroom_signal_hijackings) to fulfill my teenaged cyberpunk fantasies.

## May 2026

[forge](https://github.com/git-pkgs/forge) is a CLI akin to `gh` that works with github, forgejo, gitlab, and others.

Make your own Star Trek episode title cards using [this thing](https://trek.epicrandomness.com/#editor)

The biggest PITA of H2 is that the ergonomics of debugging sucks in comparison to just curling a JSON endpoint. [This post](https://www.clarityboss.com/blog/go-http2-cleartext-h2c-cloud-run) describes how to use HTTP2 in Golang and Google Cloudrun while forcing it to operate in cleartext (not the TLS default).

[rbw](https://github.com/doy/rbw) is a bitwarden CLI that looks like it doesn't suck.

## April 2026

[gecit](https://github.com/boratanrikulu/gecit) bypasses DPI by doing an eBPF powered version of the HTTP request smuggling attack on TLS handshakes. Send a benign TLS client hello first with a low TTL to satisfy the DPI into allowing the connection to continue. TTL drops just beyond the DPI machine. Then the real TLS client hello to the blocked site goes out over the now permitted connection. Author even made it work on MacOS and Windows with some [dirty hacks](https://bora.sh/bypassing-dpi-with-ebpf/).

## March 2026

[filestash](https://github.com/mickael-kerjean/filestash) is self hosted google drive supporting numerous backends, with knobs on.

[mactop](https://github.com/metaspartan/mactop) is `top` with deep apple silicon integration and gpu monitoring

## February 2026

[Freemocap](https://freemocap.org) uses a couple cameras to do realtime pose estimation and looks like fun. More interesting than that though is their [services policy](https://freemocap.org/services).

> "Anything that can be infinitely and losslessly duplicated is free. Examples include code, videos, documentation, and so on. Anything that cannot be infinitely and losslessly duplicated costs money. Examples include labor, cloud services, physical equipment and so on."

This reminded me of similar models I've encountered with projects like Samba and Prometheus where the software was free but byzantine and the maintainers sold consulting services which benefited from the software being utterly baffling, or Redhat selling openshift support (aka: a throat to choke). There's some kind of progression happening here but the specific milestones are not yet obvious to me.

[Hister](https://hister.org/) is a local searchable cache for your internet search results. That thing you searched for two days ago? Find it locally instead of wading through more ads and AI slop to Just Find The Thing. [Backstory](https://hister.org/posts/how-i-cut-my-google-search-dependence-in-half/).

Lateley there seem to be a lot of chatter about wireguard, tailscale, netbird, and other encrypt-all-my-traffic-and-let-me-pretend-the-interenet-a-LAN-party type solutions. [Nebula](https://github.com/DefinedNet/nebula) looks to be a bit more interesting. [Spun out of Slack](https://slack.engineering/introducing-nebula-the-open-source-global-overlay-network-from-slack/) by the team that built it for them, they claim to be built from the same cryptographic primitives developed by Moxie Marlinspike et. al for use with Signal.

## January 2026

I stumbled across the [trio python async library](https://github.com/python-trio/trio) today, and while it seems great it's [the tutorial](https://trio.readthedocs.io/en/stable/tutorial.html) that blew my socks off. A clean, concise introduction to the concepts of python async without resorting to a low level discussion of coroutines. Explaining async by starting with coroutines always felt like explaining HTTP by starting with ethernet, or explaining the digestion process by starting with covalent bonds.

A youtube channel called drew's campfire put out [this fantastic visualization](https://youtu.be/8jVogdTJESw) exploring the boundaries between chaos and order, it just keeps getting cooler.

[ctrsploit](https://github.com/ctrsploit/ctrsploit) is a toolkt for escaping container runtimes.

[Ian Servin](https://ianservin.com) is one of those aviation nerds (among other things) who likes to keep tabs on his local airspace. So naturally he built a pretty [badass aircraft tracking camera](https://ianservin.com/2026/01/13/project-skywatch-aka-wescam-at-home/) that combines computer vision, pan-tilt-zoom controling a camera, and ADS-B monitoring to automatically scour the skies for interesting targets. Code is [here](https://github.com/airplaneian/skywatch_ptz_control). Immediately reminded me of Lucas' limo in Count Zero, this shit cyberpunk af.

[grit.io](http://grit.io/) automates code changes. `s/old/new/g` on steroids.

[openchaos](https://github.com/skridlevsky/openchaos) is emojified democracy driven development, kinda reminiscient of "twitch plays pokemon".

[cloudfox](https://github.com/BishopFox/cloudfox) is a neat looking security scanner for AWS.

## December 2025

[TorrServer](https://github.com/YouROK/TorrServer) looks like a self hosted version of [put.io](https://put.io) - torrent goes in, if present in the cache, file comes out without the need for a swarm download.

[qjp](https://github.com/plainas/qjp) is a TUI for performing `jq` style queries on a JSON document.

## November 2025

[Fresh](https://sinelaw.github.io/fresh/) is a text editor with an old school edit.com look and feel.

Researchers at the University of Navarre in Spain created a [volumetric display](https://youtu.be/4wwKOXxX9Ck?si=sZphUPe1Og1hvrTn) made of vibrating rubber bands that are safe to touch, enabling tablet-like multitouch interactions with a hologram-like visualization.

[KrypteEY](https://github.com/amnesica/KryptEY) let's you communicate via the Signal protocol using any chat app.

[fssh](https://github.com/Mister-leo/fssh) lets you use your mac touchid to unlock your ssh keys.

## October 2025

[Granian](https://github.com/emmett-framework/granian) is a python application server that uses theads instead of preforked processes for workers.

[Whenever World](https://whenever.world/) indexes fiction (books, shows, films) by the time period and location the stories are set in. Find movies that take place in midieval egypt, or books set in feudal japan.

[Volatility](https://volatility3.readthedocs.io/en/latest/index.html#) analyzes RAM dumps.

## September 2025

I give it about five minutes until all Zoom calls are filled with digital puppet clones of each attendees likeness being driven by LLMs trained on slack / email / mtg transcript histories. Anyway check out [duix.avatar](https://github.com/duixcom/Duix.Avatar).

[Websocat](https://github.com/vi/websocat) is basically [grpcurl](https://github.com/fullstorydev/grpcurl) for ws://

The [net4people/bbs](https://github.com/net4people/bbs/issues) repo uses github issues as a web forum for discussing the current state of internet censorship and bypass strategies for users accessing the net from a variety of places which face oppressive access restrictions.

[Chafa](https://hpjansson.org/chafa/) provides crispy terminal graphics. The power of ANSI X3.64 compels you!

Fuck that GUI we found in August, use a [Youtube text UI](https://github.com/Siriusmart/youtube-tui) instead.

[`deck`](https://github.com/k1LoW/deck) generates a Google Slides presentation using markdown.

## August 2025

[YTSage](https://github.com/oop7/YTSage) is another take on yt-dl but with a slick looking cross platform GUI instead of a CLI.

## July 2025

[bookmarkfs](https://www.nongnu.org/bookmarkfs/) lets you mount chrome or ff bookmarks as a filesystem. 

[Satdump](https://www.satdump.org/) is definitely not news for HAM nerds but it's news to me. It's like a generic downlink app for all sorts of birds, for which they offer a [comprehensive list](https://www.satdump.org/Satellite-List/).

## June 2025

Since 2012 Nikon has been running a competition called Small World in Motion to find the best videos shot through a microscope and [the results](https://www.nikonsmallworld.com/galleries/small-world-in-motion) are fascinating.

The author of [uncloud](https://github.com/psviderski/uncloud) just announced [unregistry](https://github.com/psviderski/unregistry), a layer-aware image-push-over-ssh tool that allows you to `docker pussh` (cuz ssh ... get it?) from your local container runtime storage to the container storage on a remote machine without an intermediary registry.

State of the art text to speech models drop about every six minutes these days, but usually the example speech is pretty banal. Not today though, reclaim.ai [recently released a zero shot voice cloning model called Chatterbox](https://github.com/resemble-ai/chatterbox) with a bunch of hilarious lines of dialogue from cinema as the sample audio. Click [here](https://resemble-ai.github.io/chatterbox_demopage/) to listen to Peter Griffin deliver lines from Resevoir Dogs and Rick Sanchez deliver a kick-ass monologue from Gladiator among other hilarious examples.

I've spent a lot of time in my day job creating presentations using markdown -> revealjs and I'm always on the lookout for tool improvements in this ecosystem. Obsidian's revealJS plugin feels extremely half baked to me, and while Quarto feels more like something professionals would use I find the docs to be frustrating. (This part of Quarto is powered by pandoc, go read the pandoc docs, and then go ahead and take a wild guess which mixture of quarto args and pandoc args will combine to produce the result you want). But today I stumbled across [quarkdown](https://github.com/iamgio/quarkdown) which looks extremely compelling, specifically for producing workshops comprised of slides which contain code from external files which are part of the exercise material. Keeping slide content up to date with hands-on lab content is tedious and error prone and Quarkdown appears to solve the problem well.

## May 2025

[Ubicloud](https://github.com/ubicloud/ubicloud) looks like what proxmox could be if it were made by grown ups.

[Koukan](https://github.com/jsbucy/koukan/blob/main/FAQ.md) is a prototype mail transfer agent written by a xoogler named [John Bucy](https://www.linkedin.com/in/john-bucy-b3ba4a4/) who worked on gmail for over a decade. Its designed using an envoyproxy/envoy style filter chain approach and the author is workind towards implementing an Envoy [SMPT->gRPC gateway filter](https://github.com/envoyproxy/envoy/issues/9133).

[Serial Studio](https://serial-studio.github.io/) is a nice looking open source data visualization toolkit.

[oniux](https://gitlab.torproject.org/tpo/core/oniux) is a CLI which will launch a subprocess inside a network & user namespace wherein the only network access available is through [tor](https://www.torproject.org/).

["The One True Path"](https://www.alephic.com/the-one-true-path) is pretty fuckin bleak, which is decidedly uncool. But it sure is an interesting take. Roughly: ever increasing B2B SaaS is the answer to the Fermi Paradox.

A while ago I stumbled across [ErsatzTV](https://github.com/ErsatzTV/ErsatzTV) which lets you create your own "TV channels" out of your media collection. Today I discovered [Fieldstation42](https://github.com/shane-mason/FieldStation42) which is a similar project but built to run on a raspberry pi, simulating a set top box experience.

[Pepr](https://pepr.dev/) is a bit more NodeJS than I would normally prefer, but as a K8s admission controller it looks a hell of a lot more useful and readable than OPA's Rego.

## April 2025

Matterport is a company that hosts 3d scans of places (usually homes for sale / rent) supporting virtual tours. [Matterport-DL](https://github.com/rebane2001/matterport-dl) lets you download those scans.

[Synthesia](https://www.synthesiagame.com/) is nearly twenty years old so it counts only as "new to me" but this "guitar hero for piano" thing sure looks cool!

[inscribed.app](https://github.com/chunrapeepat/inscribed) combines excalidraw with a slideshow / presentation workflow and looks great!

A couple years ago some phycists at MIT worked with visual animators to produce an "as accurate as it can be" visualization of a proton and created [a short documentary](https://youtu.be/e2FrALuacZ4) which shows the evolution of the project.

## March 2025

[Gokrazy](https://gokrazy.org/) is not _quite_ a Go microkernel, but it rhymes. Build your Go program into a bootable image, trim much fat.

Every now and then I stumble across something from the telco world that sorta kinda overlaps with my day to day K8s work, and more often than not it feels like witnessing a traffic accident. I'm horrified, but I simply cannot look away. I hope I never actually try it, but there is a masochistic part of me that wants to [run my own LTE tower](https://open5gs.org/open5gs/docs/tutorial/01-your-first-lte/) with a [custom operator](https://github.com/Gradiant/open5gs-operator) which is of course, a statement dreamed up by the utterly deranged.

A research paper called [Differentiable Logic Cellular Autonoma](https://google-research.github.io/self-organising-systems/difflogic-ca/) can be safely placed in the pile of papers labeled "this feels immensely important but hard to understand". It's basically a method for growing a purpose built CA to achieve some specific goal as opposed to tinkering with the rules of a CA and then studying what falls out of it. Also bonus points for introducing me to [differentiable logic gates](https://arxiv.org/abs/2210.08277) (code [here](https://github.com/Felix-Petersen/difflogic) brief video summary updated with convolutions [here](https://youtu.be/FKQfMwFZvIE)) which is absolutely mind blowing. This method can achieve "beyond a million images of MNIST per second on a single CPU core"!

[PeerAuth](https://ksze.github.io/PeerAuth/) provides cryptographic verification of human beings. Use google authenticator to confirm that you are who you say you are for other people as opposed to just for software.

[This music sampling breakdown](https://youtu.be/FpaoCUEhZJM) is one of the coolest things I've ever seen. It recreates classic tunes from their constituent parts in a fun hip shaking way!

## February 2025

[GonzoPi](https://gonzopi.org/) is a DIY 3d printed hackable video camera with a custom storyteller-centric firmware that shoots and edits video, captures story structure and organizes shots into scenes and scenes into films. This is some true hacker shit.

The venerable [Soldier of Fortran](https://infosec.exchange/@mainframed767) whose work I've been following since the early days of my career when I hacked on z/OS for a living has [created](https://github.com/mainframed/Hackers-Plymouth) some pretty authentic looking [plymouth bootsplash](https://wiki.archlinux.org/title/Plymouth) screens based on the [customized laptops in Hackers](https://www.youtube.com/watch?v=qiQlZU5oWTQ).

[AncientJames](https://mastodon.social/@ancientjames) hacked up a [DIY volumetric display](https://github.com/AncientJames/multivox) and [played GTA on it](https://www.youtube.com/watch?v=9XWmm2OU4LU).

[kubeletctl](https://github.com/cyberark/kubeletctl/tree/master) is a CLI for interacting with the [undocumented kubelet api](https://github.com/kubernetes/community/issues/6016). Useful for doing diabolical k8s security shit.

A while back I worked at a company that worked extensively with satellite imagery and during that time I heard a lot about synthetic aperture radar, and though I learned a lot while working there I never really learned how SAR worked. Today on HN [this amazing blog post detailing a DIY SAR drone](https://hforsten.com/homemade-polarimetric-synthetic-aperture-radar-drone.html) showed up and broke it down for me. The author also has [an older post](https://hforsten.com/synthetic-aperture-radar-imaging.html) which details the basics.

Gem5 is certainly not new, but it's new to me and blowing my mind. It's some kind of [arbitrary hardware simulator that let's you emulate random architectures](https://www.gem5.org/) using Python no less. You can do things like pile any number of caches between a CPU of your choosing and RAM and see how performance is impacted. It seems like one of those things that everyone in a small field is well aware of and _nobody_ outside of it has ever heard of.

(Very alpha) dynamic module support for Envoy proxy has [materialized](https://github.com/envoyproxy/dynamic-modules-examples).

TProxy is [a nice looking text based L7 proxy for debugging](https://github.com/kevwan/tproxy). Kinda looks like [tshark](https://tshark.dev) with a few bells and whistles.

One of the first things I did with LLM's when they hit the scene was ask one to provide an interactive fiction / choose your own adventure style text game. It produced a pretty faithful if somewhat banal rendition for me. I suspect LLM's will make NPCs will become a lot more interesting in the near future, games being one of those places where everything is a hallucination anyway so accuracy is less important. In the meantime somebody is experimenting with having an LLM [play through a text adventure game](https://github.com/s-macke/AdventureAI) instead, which tbf falls firmly into [let AI do the dishes](https://xcancel.com/AuthorJMac/status/1773679197631701238) territory but it's interesting. 

[Tmuxp](https://tmuxp.git-pull.com/) is a session manager for tmux. Freeze a tmux session to a file and recreate it simply, edit the file to tweak it, etc. 

[Culprit](https://github.com/creachadair/culprit) is a tool that will do a binary search over a set of git commits, execute an arbitrary command which should probe the source tree for some bad thing (brokenness) and track down the commit that introduced the break.

In 2004 one of my responsibilities at my very banal sysadmin job for a ~100 person org was care and feeding of a very banal mailserver, specifically trying to keep spam and viruses out of it. I stumbled across pg's essay [a plan for spam](https://www.paulgraham.com/spam.html) which introduced my to bayesian inference. I had no idea what I was looking at, and deeply failed to understand it, but I was absolutely certain that what I was reading was important. I printed out a hard copy of the essay and kept it close by, I would idly flip through it and roll the ideas around in my head. Today is not the first time that I stumbled across [this article about Prodspec and Annealing](https://www.usenix.org/publications/loginonline/prodspec-and-annealing-intent-based-actuation-google-production), the components that drive production orchestration at Google. But every time I stumble across it I feel that same feeling I felt when I read that pg essay. There are important ideas in here.

Artem Kirsanov is a phenomenal communicator of complex topics. He recently published a stunning three part series on [dynamical systems](https://www.youtube.com/watch?v=vTTlzmCRwU4), the [mathematics of nueronal modeling](https://www.youtube.com/watch?v=zOmhHE2xctw), and the [geometry of neuronal computation](https://www.youtube.com/watch?v=gLtGVEhMFN4).

ESP32-BlueJammer is an [open source 2.4ghz jamming device](https://github.com/EmenstaNougat/ESP32-BlueJammer). Because fuck your bluetooth speaker, but also plz don't kill any insulin pump users or anything like that.

## January 2025

[Streamlink](https://streamlink.github.io/) is a a CLI for playing web videos in VLC.

Cyberpunk IRL - [restofworld.org](https://restofworld.org) is a tech publication that covers everything outside of Western countries. Their [2025 photo contest winners](https://restofworld.org/2025/tech-photography-contest-winners/) has big ["the street finds its own uses for things"](https://www.goodreads.com/quotes/682-the-street-finds-its-own-uses-for-things) energy.

The person who created the Caddy webserver seems to have created Timelinize as an all purpose self hosted [personal timeline tool](https://github.com/timelinize/timelinize). You export your data from any number of services (google location history, icloud, strava) and overlay it all onto a contiguous timeline.

Not sure I completely understand the use case, devops involves lots of Go, Python, and Bash already, but [the risor scripting language](https://risor.io/) definitely rings the "this seems useful" bell in the back of my head. Somebody made a [tool](https://github.com/risor-io/risor/discussions/259) that allows you to package a risor script as an executable.

  * note: after playing with this more I think I am actually the perfect target user for this; somebody who isn't a very capable Go programmer who nonetheless wants to hack stuff together quickly and ship it as a single binary.

Schem.io is a [diagramming tool](https://schem.io/) purpose built for interactive technical systems. It's hard to explain but if you're an SRE you will probably find this exciting. [This video](https://youtu.be/idUW5sYV2oE?si=YfoB1JeRMB71l0oF) helps.

History of the Universe [is my new favourite youtube channel](https://www.youtube.com/@HistoryoftheUniverse). Hardcore physics and cosmology with stunning visuals and compelling narative. It's like if [PBS Space Time](https://www.youtube.com/channel/UC7_gcs09iThXybpVgjHZ_7g) was a glossy story book.

QRFrame is a [stylish, programmable, and open source](https://qrframe.kylezhe.ng/) QR code generator.

ebook2audiobook does what it says, it's an [app](https://github.com/DrewThomasson/ebook2audiobook) to turn an ebook into an audiobook, supports voice cloning.

WirelessAndroidAutoDongle is an [open source project](https://github.com/nisargjhaveri/WirelessAndroidAutoDongle) that turns a raspberry pi into a wireless android auto adapter. I paid $100 bucks for a commercial one like a _sucker_.

dnscontrol is a [DSL from StackExchange](https://github.com/StackExchange/dnscontrol) for generating DNS configurations. Not sure why one would use this over something like terraform or external-dns but it does seem cool.

Tile38 is a [geofencing event service](https://tile38.com/). Get notified by mqtt, sqs, NATS, etc. when things enter / exit a geofence.
