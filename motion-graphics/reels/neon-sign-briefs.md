# Neon sign reels 136 to 140

One reel per cloud session. Read `skills/motion-neon-sign/SKILL.md`, then `reels/135-english-neon-sign/film.py` (the finished example), then your section below.

## The same for all five

- 1080x1920, 30 fps, as long as the voice plus about 1.5 seconds: 25 to 27 seconds in all, never more than 28. That is the length of most videos already in the library (reels 1 to 65 run 25 seconds on average). The voice is already cut: `studio/public/vo/<id>/`. Do not change it, and do not generate a voice.
- Each reel must be a new sign with its own idea, layout, colours and camera moves. Do not reuse the SPRING CAMPAIGN sign or its shot order. Keep the street, the light, the glass, the wet ground and the rules of the skill: they are what makes it look filmed.
- Frame 0 has tension and one focal point. The story must be clear with the sound off: what is wrong, why, the fix, the reply.
- Real sign logic: one tube has one colour, a tube is on, off, weak or flickering, and nothing slides or morphs. Movement comes from tubes lighting one after the other, the camera, rain, smoke and sparks.
- Everything readable stays inside x 70 to 1010 and y 270 to 1300. The words that carry a shot are never cropped, and tubes do not overlap other tubes or labels.
- Captions never cover a tube or a label. Give a line its own height (fourth value) where needed, and leave a caption out when the sign already says it large. Captions end before a cut.
- End on a second sign straight on the brick, lighting with the voice and held about 1.5 seconds: the envelope mark and `Mailinfra`, the offer in the reel's language, and `mailinfra.co`.
- Keep it light. The library is mostly clean, simple graphics, so do not chase extra realism: at most 20 light groups per stage, 5 or 6 views, 2 plates each, 64 samples, two rounds of checks (a third only for a real fault). A clear story matters more than fine detail.
- The file to deliver is about 20 MB.
- Letters missing from `tools/neon_type.py` are added there as single strokes with bent corners. Print a proof sheet and compare it with a real font before using them.
- No people, no hands, no company names other than Mailinfra, no digits on the sign.
- Labels on boxes use Latin letters. Allowed: YOUR REAL DOMAIN, SENDING DOMAIN, or the ones named below.

## 136-english-neon-arrow (English, Brian)

A big roadside arrow sign on the wall. INBOX sits at the top right, SPAM at the lower left. One box, YOUR REAL DOMAIN, feeds one thick arrow made of 6 to 8 segments that chase.
1. "Starting route... to the inbox": INBOX lit, the arrow chases towards it, fast.
2. "one domain, full speed": the chase gets too fast and too bright, the box smokes. On "You have arrived. At spam." INBOX dies, the other branch strikes and points at SPAM, which lights red.
3. "Recalculating": everything is dark except a weak buzz. "Separate sending domains. Start slow.": three thin side lanes, one from each of three SENDING DOMAIN boxes, light segment by segment, slowly.
4. "You have arrived. Inbox.": INBOX strikes, a green envelope lights beside it.
Offer: START FREE, mailinfra.co, ONLY PAY WHEN IT WORKS.

## 137-hindi-neon-gym (Hindi, Sanket)

A gym sign: a large barbell, one bar tube and four pairs of plates as upright tubes, tall inside and short outside. Above it the word जिम in Devanagari, bent as tubes with its head line. Small words INBOX and SPAM at either side below.
1. "sabse bhaari weight uthaoge?": all plates strike at once, far too bright; the box YOUR REAL DOMAIN shakes. "Nahi na.": the first tubes stutter.
2. "poori list ko email kyun? Seedha spam.": the breaker trips, sparks, the plates die from the outside in, SPAM lights red.
3. "Warm-up matlab, thoda aaj. Thoda zyada kal.": three SENDING DOMAIN boxes switch on; the plates come back one pair at a time, each a little stronger.
4. "Kuch hafte baad... wahi email. Seedha inbox mein.": the full barbell, जिम and INBOX lit, a green envelope strikes.
Offer: FREE MEIN START KARO, mailinfra.co.
Captions, `CAPTION_FONT = "Poppins-SemiBold.ttf"`, word range (end not included) and text:
0-4 जिम के पहले दिन... | 4-8 सबसे भारी वेट उठाओगे? | 8-10 नहीं ना। | 10-14 तो नए इनबॉक्स से, | 14-17 पहले ही दिन, | 17-22 पूरी लिस्ट को ईमेल क्यों? | 22-24 सीधा स्पैम। | 24-28 वार्म-अप मतलब, थोड़ा आज। | 28-31 थोड़ा ज़्यादा कल। | 31-34 कुछ हफ़्ते बाद... | 34-36 वही ईमेल। | 36-39 सीधा इनबॉक्स में। | 39-42 Mailinfra ये वार्म-अप | 42-45 खुद चलाता है। | 45-49 फ्री में स्टार्ट करो।

## 138-hindi-neon-snake (Hindi, Raju)

A snakes and ladders board as a neon sign: INBOX at the top, SPAM at the bottom, a long curling snake whose body is 7 or 8 tube segments with a head and an eye, and two ladders of two rails and rungs. Small envelopes at fixed places are the player's piece: only one is lit at a time. Give the snake a sickly yellow-green or red that differs clearly from the ladders.
1. "Saanp seedhi yaad hai?": the snake's eye and head alone in the dark, then the board strikes.
2. "poori list ek hi din mein bhej dete hain": the envelope jumps up fast. "Aur seedha... saanp.": the snake lights from head to tail, the envelope goes down its body place by place, SPAM lights red, the rest dies.
3. "Pehli seedhi", "Doosri": the first ladder, then the second, lights rung by rung from the bottom. Under them boxes marked SENDING DOMAIN.
4. "Reply aa gaya!": the envelope reaches INBOX, INBOX strikes, a green envelope answers. The snake is dark.
Offer: FREE MEIN START KARO, mailinfra.co.
Captions, `CAPTION_FONT = "Poppins-SemiBold.ttf"`:
0-4 सांप-सीढ़ी याद है? | 4-10 कोल्ड ईमेल भी वही गेम है। | 10-14 जल्दी जीतने के लिए, | 14-17 लोग पूरी लिस्ट | 17-21 एक ही दिन में | 21-24 भेज देते हैं। | 24-27 और सीधा... सांप। | 27-29 पहली सीढ़ी: | 29-33 कोल्ड ईमेल के लिए | 33-35 अलग डोमेन्स। | 35-36 दूसरी: | 36-40 रोज़ थोड़ा-थोड़ा वार्म-अप। | 40-43 रिप्लाई आ गया! | 43-47 सीढ़ियां लगाने का काम | 47-49 Mailinfra का। | 49-53 फ्री में स्टार्ट करो।

## 139-hinglish-neon-club (Hinglish, Guddu)

The front of a night club called INBOX. The spam filter is the bouncer, and he speaks. A dark steel door in the brick, a large INBOX sign over it, and beside the door a sign NO ENTRY: NO is red, ENTRY is warm white, on separate groups. A queue of small envelopes stands in a row along the wall.
1. "Namaste. Main hoon spam filter.": the door with NO ENTRY buzzing, INBOX above it.
2. "Naya domain, aur itne saare emails ek saath?": the whole queue strikes at once in one hard flash, all wired to one box, NAYA DOMAIN. "Spam.": NO flares, the queue dies in sparks.
3. "Alag sending domains. Aaram se warm-up kiye hue.": three SENDING DOMAIN boxes, the envelopes light one by one, calm and green.
4. "Jao, inbox mein.": NO stutters and goes out, so the sign reads ENTRY; a line of light round the door strikes and INBOX goes to full.
Offer: FREE MEIN START KARO, mailinfra.co, PAISE TAB JAB KAAM KARE.
Captions: the words of words.json in short phrases, Latin letters.

## 140-hinglish-neon-clinic (Hinglish, Pari)

A late night clinic sign: a cross made of an outline tube, the words INBOX CLINIC, and under them a wide heartbeat line of 9 or 10 tube segments that light from left to right like a monitor. Beside it a separate straight red tube: the flat line. The patient is the domain.
1. "Haan, boliye. Reply nahi aa rahe?": the heartbeat runs, weak and uneven. "Chalo, scan karte hain.": a bright sweep.
2. "Yeh dekho. Domain.": hard cut to the one box everything hangs on, EK HI DOMAIN. "sab ek hi domain se jaa rahe hain": cables, smoke. "Isiliye sab spam mein.": the heartbeat dies, the flat red line lights, and SPAM in red.
3. "Ilaaj simple hai. Cold email ke liye alag domains.": three SENDING DOMAIN boxes; the heartbeat returns, one segment at a time.
4. "Ab scan karo. Dekha? Inbox.": a full, steady pulse in green, the cross and INBOX at full, an envelope strikes.
Offer: FREE MEIN START KARO, mailinfra.co.
Captions: the words of words.json in short phrases, Latin letters.
