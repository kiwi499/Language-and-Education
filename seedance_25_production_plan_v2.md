# The Days We Remember — Seedance 2.5, five-part plan

This is a **new plan** based on the current [`footage_final.txt`](./footage_final.txt) characters and complete Scenes 1–3. It does not overwrite the earlier Seedance or Flow plans. It uses **five separate audiovisual generations**, each **under Seedance 2.5's 30-second limit**, with a planned total of **128 seconds**. The script's original 130–135-second target is not a minimum; the assignment's requirement is **under 140 seconds**. Do not create dead air to hit an arbitrary number.

**Verified capability:** ByteDance says Seedance 2.5 [generates up to 30 seconds of video and audio in one pass](https://seed.bytedance.com/en/blog/one-take-creation-flexible-referencing-introducing-seedance-2-5), supports image/video/audio references and extensions, and can direct multiple shots within a generation. These are *capabilities*, not guarantees of exact dialogue, accent, subtitle spelling, frame-accurate cuts or identity preservation. Duration and extension/assembly controls depend on the site through which you access Seedance; confirm its actual interface before paying for generations.

> **Important assembly constraint:** Five 30-second-or-shorter outputs are not automatically one 128-second movie. ByteDance describes multi-round extension, but its [product page](https://seed.bytedance.com/en/seedance2_5) says extensions may be limited to two in some interfaces; a 27-second base plus two 30-second extensions does **not** reach this film's length. If the Seedance interface you use cannot extend enough times **and** has no way to arrange/export five clips as one video, you will need a separate joining tool. A prompt cannot bypass that interface limit. The five blocks below remain a usable shot-and-dialogue plan regardless.

## Locked story and reference sheet

**Programme:** *The Days We Remember*, an ordinary contemporary UK radio show collecting people's memories. The main guest's garden and comfortable UK childhood were **real**; her accent did not tell the listener that she was white or born in Britain. The producer privileges her voice as a programme opener while retaining another woman's Liverpool story later. He is not a villain.

**Room:** one modest contemporary UK radio studio. Audio desk and computer at screen-left; Assistant sits there, Producer stands slightly behind/to her right. Closed corridor door rear-right; guest chair/microphone near that door; window on screen-left; ON AIR lamp unlit until the very end. Eye-level 35–50 mm camera, soft overcast daylight and a small warm desk lamp. Preserve this geography, lighting, and clothes in every generation. Realistic skin, eyes, hands and speech movements; no luxury advert gloss or time-travel production design.

**Producer:** British man around fifty, short greying hair, navy knit or understated dark jacket, practical and quietly decisive. Natural contemporary British male speech, lower and quicker than Guest; never a theatrical villain.

**Assistant:** British woman around thirty, partly tied-back dark-brown hair, charcoal/muted top. At the computer. Conversational British English, light and responsive, distinct from Guest's more formal voice.

**Guest / Protagonist:** Indian-born South Asian woman in her late thirties, medium-brown skin, dark eyes, dark hair neatly tied back, well-cut contemporary coat over simple clothes. She came to the UK with financially comfortable parents at five and grew up there. Her **English voice is audibly upper-class / RP-like British English**: polished, lightly old-fashioned, deliberate consonants and measured, composed phrasing—noticeably evocative of a country-house drama, but **not a joke, a fake accent or a caricature of royalty**. Her **recorded voice and her live voice must be the same person's voice and the same accent**. She briefly speaks natural Hindi to her mother, then resumes **that identical English accent**. She has a face only **after the door opens in Part 4**. No Guest photograph, portrait, body, hand, reflection, avatar or visual reference in Parts 1–3. A *voice-only* reference may be used there if the selected Seedance interface allows it without supplying her image.

**Other contributor:** unseen adult woman, natural Liverpool / Scouse English, warm and intelligible; the different accent is never played for laughs or marked as unintelligent. **Mother:** neither seen nor required to say an audible line. Phone call and Guest's Hindi suffice.

**References:** Create or select the same studio and character images inside the chosen AI platform if it supports references; label their actual roles in each generation rather than assuming any fixed `@Image1` upload order. Generate Part 1 first and treat its successful Guest sound as a voice reference in Parts 3–5 if your interface supports audio or video references. Do not supply a Guest image in Parts 1–3 just to stabilize her voice; **preserving the reveal takes precedence**. The scene where we hear her for the first time is the *voice acceptance test*: if it is not a credible upper-class British woman's voice, remake it before generating the reveal. If exact same voice cannot be maintained later, the central mechanism fails; written prompts alone do not solve this.

**Sound grammar:** Recorded submissions sound faintly filtered by the studio speakers; live conversation has natural room presence. No soundtrack under dialogue, no musical sting or shocked intake of breath at the reveal, no footage depicting the house, roses, pond, Liverpool docks, India, or a white aristocratic family. Human viewers imagine those images from words and accent. No religious symbols or stereotypes. Spoken English is intelligible and natural, Hindi is brief and correctly spoken. Only the final card and the short Hindi subtitle may contain generated overlaid text.

## Five generation budgets

| Part | Output length | Cumulative | Story unit |
| --- | ---: | ---: | --- |
| 1 | **27 s** | 0:27 | Entire unseen Guest memory; Assistant responds |
| 2 | **23 s** | 0:50 | Producer invites Guest; Liverpool submission; Assistant's assessment |
| 3 | **22 s** | 1:12 | Producer chooses order; Assistant moves both clips; brief Guest replay; Producer confirms |
| 4 | **27 s** | 1:39 | Door opens and Guest first appears; welcome/reply; phone call in Hindi |
| 5 | **29 s** | **2:08** | Mother's question and biography; “Shall we?”; ON AIR lamp; final question card |

**Total = 128 seconds.** Sub-times in the prompts are *pacing targets*, not frame-accurate outputs. A line must finish naturally before the next speaker starts. If a generated clip contains unwanted silence or wrong dialogue, regenerate/refine it rather than speeding the accent into an unnatural cadence.

## Part 1 — 27 seconds: the disembodied voice

**References:** Studio, Producer, Assistant. Optionally Guest **voice** reference, **never Guest visual**.

**Production purpose:** Give Guest's whole opening story to **one** AI generation so it does not recast her midway through the memory. Let the audience build its own image. End Part 1 just after Assistant's response; Producer speaks in Part 2.

**Prompt — submit only this block for Part 1:**

> Create a 27-second photorealistic 16:9 short-film scene with synchronized natural sound. Fixed small contemporary UK radio studio: computer/audio desk and seated Assistant on the left, Producer standing behind/to her right, closed corridor door rear-right, empty guest chair and microphone near the door, ON AIR lamp OFF. Soft grey daylight and practical warm desk light. 0–3 s: eye-level wide establishing shot; Assistant presses play and falls silent. 3–22 s: a completely UNSEEN female radio guest speaks continuously from the STUDIO SPEAKERS, not from Assistant or Producer. Her voice is distinctly upper-class RP-like British English, poised and lightly old-fashioned but a genuine woman's speaking voice, not parody. Exact uninterrupted recording: “On summer mornings, Mum opened the windows before breakfast. Beyond the gravel drive, the garden ran down to a little pond. She'd be among the roses, sleeves rolled up, calling me in before the tea got cold.” Cover her voice with a calm over-the-shoulder view of the listeners, a brief playback-control detail and a steady listening two-shot. Both visible mouths remain shut; the guest is never seen, pictured, reflected or silhouetted. NO visual of house, garden or white family. 22–27 s: recording ends; Assistant glances toward Producer and says warmly, “I can almost see that garden.” Producer listens without speaking. Keep lighting and camera axis stable; no subtitles, music or extra dialogue.

**Check Part 1 before continuing:** Guest must be the *only* recording speaker and must finish the memory without missing “tea got cold.” Assistant must not deliver any part of Guest's monologue. Preserve this successful clip as a reference for her later voice if possible. If the voice is too exaggerated or not convincingly upper-class British, regenerate Part 1 first.

## Part 2 — 23 seconds: invite the voice, hear an alternative

**References:** same studio, Producer, Assistant; optionally previous successful Part 1 as room/voice reference. **Do not supply Guest's visual reference.** Liverpool voice is separate from Guest and Assistant.

**Prompt — submit only this block for Part 2:**

> Generate a 23-second photorealistic continuation in the EXACT SAME contemporary UK radio studio, same Producer and Assistant faces/clothes and same desk-door geography. No protagonist face or guest image. 0–8 s: the Guest recording has ended; from the desk side, Producer turns toward seated Assistant and says only, “That’s a beautiful opening for The Days We Remember. Invite her to the studio.” Assistant listens, then clicks a second submission. 8–18 s: from the monitors, an OTHER, unseen adult woman speaks a single complete line in natural, clear Liverpool/Scouse English, never a caricature: “Dad used to take me down to the docks before the first ferry crossed the Mersey.” Assistant and Producer keep closed mouths and pay attention; over-shoulder shot of plausible audio waveform, no dock visuals. 18–23 s: recording stops, Assistant looks up and says, “That's a strong story too.” Producer listens silently; end with him looking at the editing screen, ready to decide. Voices must be assigned exactly: Producer first, Liverpool recording second, Assistant last. No overlapping speech, extra words, subtitles or music.

**Check:** producer's line and Liverpool recollection should both finish. The recorded contributor is *not* Guest's RP-like voice. If the model misattributes a line to the visible Assistant, rerun before proceeding.

## Part 3 — 22 seconds: the producer's choice

**References:** same studio, Producer and Assistant; optionally Part 1 **as Guest voice reference**, never a Guest image. Continue after Producer's glance at the screen. Both audio submissions must remain intact.

**Prompt — submit only this block for Part 3:**

> Generate a 22-second photorealistic scene in the SAME radio studio with the SAME two visible staff members. Door closed; guest chair empty; red ON AIR light OFF. 0–6 s: Producer, standing just to Assistant's right, says matter-of-factly, “Keep it after the opening. Try the garden story first.” No sneer or explicit speech about accent, class or prejudice. 6–14 s: close camera detail of Assistant selecting the garden recording with the mouse, dragging it to the FIRST radio-programme slot, and placing the Liverpool docks recording immediately AFTER it. Show both waveforms still present; do not depend on perfectly readable AI-made interface labels. No dialogue while the mouse moves. 14–18 s: Assistant briefly plays the SAME Guest recording from Part 1, only its exact opening words, “On summer mornings, Mum opened the windows”; it must sound like the *same* RP-like woman, through the monitors. 18–22 s: the playback stops and Producer says, “Yes. That has the feel we want at the top.” Camera ends facing the familiar closed corridor door. Guest has still not appeared in any picture, reflection or thumbnail. Natural room sound, restrained eye-level camera, no music or generated explanatory titles.

**Check:** if the brief replay is voiced by someone else, replace it within Seedance using reference-guided editing if available, or make 14–18 s **nonverbal playback activity** and keep Producer's exact line. Avoid a wrong voice: repetition is less important than Guest's continuity. The Liverpool story is not deleted. Part 3 should finish with the door **closed**, ready for Part 4.

## Part 4 — 27 seconds: first sight, same voice, family call

**References:** same studio/Producer/Assistant. **Only now** introduce Guest's visual reference: Indian-born South Asian woman in her late thirties, medium-brown skin, dark eyes, tied-back dark hair, well-cut contemporary coat. If possible include the successful Part 1 recording as **voice reference only**, and an end frame/room reference from Part 3 for continuity. Keep the Guest's face consistent throughout Parts 4–5.

**Prompt — submit only this block for Part 4:**

> Generate a 27-second photorealistic continuation in the same UK radio studio. 0–3 s: from INSIDE the studio, the corridor door established in the previous parts opens. For the FIRST TIME we clearly see Guest: an Indian-born South Asian woman about 38 in ordinary contemporary smart clothes, not period costume. No shocked reaction or music cue. 3–10 s: Producer turns at a normal social distance and warmly says, “Thank you for coming in. Your garden story stayed with us.” Medium two-shot; Assistant is still at the computer. 10–17 s: Guest answers with the EXACT SAME poised, recognisably upper-class RP-like British English female voice as the previously UNSEEN recording: “Mum would be delighted. She spent years getting those roses to grow.” Her mouth matches; she does NOT adopt an Indian-English accent on appearing. Producer listens silently. 17–27 s: Guest's phone vibrates; she takes a brief call from her mother while standing near the door and says in natural Hindi, “माँ, मैं स्टूडियो पहुँच गई हूँ। बाद में फ़ोन करूँगी।” She ends the call; mother is never seen or heard. Producer and Assistant wait quietly. Keep her English and Hindi belonging to one woman, not two characters. If accurate text is possible, show one restrained English subtitle for Hindi only: “I'm at the studio, Mum. I'll call you afterwards.” No extra dialogue, stereotyped Indian cutaways, narration or dramatic music.

**Check:** reveal the guest no earlier than the door opening. Test the English against Part 1 before continuing. Incorrect Hindi or gibberish subtitles should be regenerated or locally corrected with Seedance's targeted edit if that function exists on your access platform; do not claim an unreadable subtitle is acceptable if the finished film requires it.

## Part 5 — 29 seconds: her history, the recording light, the question

**References:** Part 4's final appearance and the same Studio, Producer, Assistant and Guest; Part 1 if supported as Guest's English voice reference. Keep Guest standing beside the door at the start, then moving across to the established guest chair; no teleportation or new room layout. The last six seconds are a plain card, part of **this same generation**, so no sixth audiovisual clip is required.

**Prompt — submit only this block for Part 5:**

> Generate a 29-second photorealistic closing sequence that starts IMMEDIATELY after Guest ends the Hindi phone call, in the exact same UK radio studio. Preserve her face, coat and the original upper-class RP-like British English voice. 0–3 s: Assistant looks to Guest and asks naturally, “Was that your mum?” 3–17 s: Guest calmly puts away her phone and takes a few real steps from the door to the guest microphone, answering in the SAME English voice heard in Part 1: “Yes. She talked me into doing this. When we moved here from India, she planted those roses before we'd even unpacked.” This is ordinary conversation, not an identity speech; Assistant and Producer listen with closed mouths and no startled expressions. 17–20 s: Producer gently asks, “Shall we?” Guest gives a small silent nod. 20–23 s: she sits and slightly adjusts the microphone; the red ON AIR recording light turns on for the FIRST TIME. At the instant the red light turns on, HARD CUT TO PURE BLACK. 23–29 s: on black, display only this EXACT centered readable off-white sentence, with no other graphic: “What did you think you knew when you heard the voice?” Hold the card silently for six full seconds. No second garden reading, no extra spoken words, no music sting, no credits or logo.

**Check:** the Guest's line must end after **“unpacked”** (the source script leaves its closing quotation mark off, but contains no further dialogue). Her English before and after Hindi must be identical. The final card is **six seconds**; if Seedance misspells it, use its available targeted edit or a separately generated black card image on the same platform. If the interface cannot precisely repair text and cannot append a card, do not silently submit gibberish as the academic question.

## Final assembly and quality gate

**Sequence:** Part 1 → Part 2 → Part 3 → Part 4 → Part 5. Use Seedance **extension** if your interface permits four successful appends **without changing existing dialogue**; if it does not, use an in-platform stitch/export feature if offered. Otherwise the five generated MP4s still need to be joined somewhere: Seedance's *30-second-per-generation* feature by itself does not produce one 128-second MP4. Verify available controls **before** investing credits. Do not claim a five-part deliverable is automatically one film.

**Priorities, in order:** (1) Guest voice convincingly upper-class British and unchanged across her recorded/live English; (2) she remains invisible in Parts 1–3 and appears at the door in Part 4; (3) real UK childhood and India-to-UK move both remain true; (4) Liverpool story is kept, not mocked; (5) exact sequence of actions and complete intelligible lines; (6) natural camera continuity and a readable six-second final question; (7) exported duration **< 140 seconds**. Seedance's timestamp controls are guidelines, not guaranteed timecodes. Revise the failing part rather than compressing dialogue into unnatural speech.

**References:** [ByteDance Seedance 2.5 announcement and 30-second/multi-reference description](https://seed.bytedance.com/en/blog/one-take-creation-flexible-referencing-introducing-seedance-2-5); [ByteDance product page](https://seed.bytedance.com/en/seedance2_5); [BytePlus official prompt guide, including sample timestamped shot lists](https://console.byteplus.com/ark/region:ap-southeast-1/docs/seedance-2-5-prompt-guide).
