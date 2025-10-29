+++
title = 'Back into NLP'
date = 2025-10-11T17:10:47+08:00
draft = true
+++
> **Rant warning:** Large portions of this post involves me complaining about my old laptop.

I've always been interested in NLP. Partially motivated by my raison d'être to empower the Kadazandusun language. NLP is among the most compute-intensive fields of deep learning, and being a college student I had no access to that necessary compute.

I never wanted to do hyper-intensive workflows for NLP. I just wanted enough compute that's portable that can run small models to at least participate in NLP instead of being a passive ChatGPT, Gemini, or Claude consumer.

Excuse my first world problem complaint. For nearly 5 years I endured life with a really crappy Acer laptop. It was a 15.6" plastic whale of an underpowered laptop. More specifically, it had a Core i7 processor (can't be bothered to look up the exact chip) with 8GB of DDR4 RAM, and a GT520M GPU (no CUDA). It had a whopping 2 hours of battery life on a full charge, both on Windows 11 and Pop!_OS. That's on very light workloads, by the way.

## Some backstory

The only reason why I ended up with that crap laptop was because of timing. It was during lockdown, and classes had already started remotely (I was enrolled in Universiti Malaya at the time). I was borrowing my mom's Lenovo, but she had online classes of her own. I was in the middle of a class when she made that purchase.

I had to get my own laptop quickly because, well, classes don't stop for anyone. Life had to go on, even on lockdown. And that necessity led to a huge laptop shortage in Sabahan stores. She went to Karamunsing to look for laptops. I still kinda regretted not skipping those classes and went with her instead. She never bought her tech anywhere else than those scummy Karamunsing stores selling overpriced 💩.

She posted some models via WhatsApp, and at first I picked a cheaper Dell. But a scummy salesman recommended that crappy Acer with a crap GPU because having a GPU helps with video editing. That's what my mom was told and I'm still wondering how I managed to believe in that line of reasoning at the time. Did I mention that particular laptop was a **display unit**? 🤦‍♂️

I ended up not using the GPU anyway, because Kdenlive still doesn't support GPU acceleration anyway (and there's a snowball's chance in hell I was gonna run Premiere on it). Being a display unit, it turns out that the internal PCB has seen some stuff. I had to pay RM400 out of my own scholarship money to replace the NVME SSD that would randomly heat up (probably a shorted trace somewhere). My mom paid ~RM3400 for a broken laptop, and in total that thing costed RM3800, for something worth probably RM900 at most.

It wasn't just that, the battery had problems charging, I had to do all sorts of hacks just to get it to charge to its full capacity. The hardware was 💩, and I ended up using Linux on it for most of its life. Running Windows ontop of that crap hardware will only turn me insane.

## What I considered before a Mac

The MacBook Air was far from my first choice. I had my eyes set on a ThinkPad for a very long time. Nearly everyone in the Linux community recommended a T480. Ironically it was prohibitively expensive for me, even more so than an Air. I understand that the ThinkPad might last even longer than the Mac I ended up getting, but it was just poorly aligned with my needs and what I could afford.

With the education discount, the Mac started looking very attractive. So I ended up getting an 13" M4 MacBook Air with 24GB of RAM. I wanted to max out the 32GB, but at that point it's RM760 more for just 8GB more, and I feel that throughout the lifespan of this Mac, I'll never need 8GB more, and if I ever will, I'll just pay a remote compute provider <<RM760 cumulatively for even more VRAM, proper cooling, and uptime guarantees.

## So what NLP have I done so far?

I've run some models locally with Ollama. More specifically, trying to test models that can translate natural language prompts into tool-calling. I find it hard to believe that there are other laptops out there that can do it this efficiently. The 20b gpt-oss model did heat it up quite a bit, but the Air is fanless. On battery I still get at least 30 tokens/sec. It barely made a dent in the battery percentage.

For my capstone team project, I'm adding an extra feature to use agentic tool-calling so that spoken natural language commands get parsed by an agent that leads to predefined actions on an autonomous UGV. Is that a good idea? No. Is it cool? Yes. Will it help me get an A on that course? Yes, if I manage to make it park itself.
