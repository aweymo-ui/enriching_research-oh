---
title: Home
layout: page
---

<div class="hero-logo-wrap">
  <img src="{{ '/images/eva-mae-bell.png' | relative_url }}" class="hero-logo"
       alt="Person seated speaking with glasses earrings and a patterned dress.">
  <p class="hero-caption"><em>"Eva Mae Bell," Rural Women's History Project, <a href="https://www.lib.uidaho.edu/digital/rwhp/items/rwhp040.html" target="_blank" rel="noopener">University of Idaho Library Digital Collections</a>.</em></p>
</div>

<details class="section" markdown="1" open>
<summary><h2 id="overview">Overview</h2></summary>

**Enriching Research Projects with Oral History** is part of the Graduate Student Essentials Workshop Series, presented September 29, 2026.

This page is a reference companion to the workshop. It covers the oral history resources at the University of Idaho Library, how those collections are organized and searched, and examples of how interviews can support research in nearly every college on campus.

**Workshop goals:**

- Learn about the oral history resources at the University of Idaho.
- Understand how the collections are organized, so you can search them effectively.
- Explore a range of interviews and see how they can be applied to research projects across disciplines.

</details>

<details class="section" markdown="1">
<summary><h2 id="digital-collections">Digital Collections</h2></summary>

The [Digital Collections at the University of Idaho](https://www.lib.uidaho.edu/digital/){:target="_blank" rel="noopener"} are the starting point for everything covered here. 

If you haven't explored the digital collections yet, it's worth browsing the full list. Many collections that aren't labeled as oral history still contain recorded interviews, audio and first-person accounts.

</details>

<details class="section" markdown="1">
<summary><h2 id="how-collections-are-built">How the Collections Are Built</h2></summary>

### CollectionBuilder

The library's digital collections are built with [CollectionBuilder](https://collectionbuilder.github.io/){:target="_blank" rel="noopener"}, an open source framework for creating digital collection websites from a spreadsheet of metadata and a folder of files. Because the sites are static, they're fast, inexpensive to host and easy to preserve.

- **Build your own:** CollectionBuilder publishes [open source documentation](https://collectionbuilder.github.io/cb-docs/){:target="_blank" rel="noopener"} if you want to create a collection site for your own research materials.
- **Standard audio item:** [an audio recording from the 1918 influenza collection](https://www.lib.uidaho.edu/digital/1918flu/items/spanishflu035.html){:target="_blank" rel="noopener"} shows how a typical audio item is presented: a player and item-level metadata.
- **Oral History as Data item:** [an interview from the Hispanic Oral History Project](https://www.lib.uidaho.edu/digital/hohp/items/hohp035.html){:target="_blank" rel="noopener"} shows the enhanced oral history format, with a synchronized, searchable and tagged transcript.

Comparing the two examples shows the difference between finding an interview and being able to search *inside* it.

### Oral History as Data (OHD)

[Oral History as Data](https://oralhistoryasdata.github.io/){:target="_blank" rel="noopener"} is a CollectionBuilder template designed for interview collections. It pairs each recording with a transcript that is broken into segments, tagged by subject and linked to timestamps. Researchers can search across the dialogue, filter by topic and jump directly to the point in the audio where a subject comes up.

</details>

<details class="section" markdown="1">
<summary><h2 id="collections">Oral History Collections</h2></summary>

#### Context Podcast Digital Collection

[Context Podcast Digital Collection](https://www.lib.uidaho.edu/digital/context/){:target="_blank" rel="noopener"} is the largest OHD collection so far.

#### Alice Coltrane: Jazz Spiritualism

[Alice Coltrane: Jazz Spiritualism](https://www.lib.uidaho.edu/digital/coltrane/items/alice_13.html){:target="_blank" rel="noopener"} is a single, in-depth recording produced for a Berry Fellowship. It shows how the OHD format can support a deep dive into one recording, not only a large set of interviews.

#### Hispanic Oral History Project

The [Hispanic Oral History Project](https://www.lib.uidaho.edu/digital/hohp/){:target="_blank" rel="noopener"} was the library's first bilingual oral history project, with interviews and transcripts available in both Spanish and English.

#### Taylor Wilderness Research Center Oral Histories

The [Taylor Wilderness Research Center oral histories](https://www.lib.uidaho.edu/digital/taylor-archive/oral_histories/){:target="_blank" rel="noopener"} are a natural-sciences-oriented collection. They profile the people who supported research at the station, which is a reminder that scientific work depends on a community of people whose stories rarely appear in published findings.

#### Latah County Oral History Collection (work in progress)

The [Latah County Oral History Collection](https://www.lib.uidaho.edu/digital/lcoh/){:target="_blank" rel="noopener"} is the library's current major project and the source of the discipline examples in [Research Ideas by Discipline](#research-ideas).

**Accessibility challenges.** Older oral history collections are often hard to use. The recordings vary in audio quality, and without full, accurate transcripts, the content can't be searched and isn't accessible to users who are deaf or hard of hearing. Making a collection like this usable means producing transcripts at scale and then making those transcripts searchable in a meaningful way.

**Transcription process.**

- [Ohmsi-kit](https://github.com/Scholarly-Projects/ohmsi-kit){:target="_blank" rel="noopener"}
    - Supports a tiered workflow, where the transcription approach depends on the fidelity of each recording. Clear recordings can move quickly through automated transcription, while poor-quality audio gets more manual attention.
- [Transcript Mining](https://github.com/Scholarly-Projects/transcript_mining_base/blob/main/script.py){:target="_blank" rel="noopener"}
    - Tags transcripts automatically using subject dictionaries. Words that look or sound alike are a key challenge for this kind of automated tagging:
        - **Homophones** sound the same but differ in meaning or spelling (*sea* and *see*).
        - **Homographs** are spelled the same but differ in meaning or pronunciation (the *bark* of a tree and the *bark* of a dog).
        - **Homonyms** can be homophones, homographs or both.
    - A dictionary that tags every instance of a word without context will produce false matches, so the tag lists need careful review.

**Interview-level vs. dialogue-level metadata.** Traditional oral history cataloging describes the interview as a whole: who was interviewed, when, and the general topics covered. OHD adds dialogue-level metadata, where individual passages within the transcript are tagged by subject. This is what allows a researcher to find every passage about, for example, blister rust camps across hundreds of hours of audio without listening to each interview in full.

</details>

<details class="section" markdown="1">
<summary><h2 id="why-it-matters">Why This Matters for Researchers</h2></summary>

Oral history collections are a notoriously underused primary source.

- **They come from non-scholarly perspectives.** Narrators speak from lived experience, not from within an academic discipline. Their accounts often contain information that applies to many fields, even ones the interviewer never had in mind.
- **They add authenticity and perspective.** First-person testimony brings voices into your research that are often missing from official records.
- **They ground abstract ideas in a specific time and place.** A theory about rural economies, disease transmission or land use becomes concrete when it's tied to a person describing what happened on their farm, in their town, in a particular year.

</details>

<details class="section" markdown="1">
<summary><h2 id="research-ideas">Research Ideas by Discipline</h2></summary>

The examples below draw on the Latah County Oral History Collection. Each college includes project ideas for specific departments and centers, plus a featured clip: an interview identifier and the opening words of a passage to start with.

### College of Agricultural & Life Sciences

- **Plant Sciences:** Document historic and wild plant use (camas, huckleberry, bunchgrass, orchards, potatoes) to inform heritage-crop or native-plant research.
- **University of Idaho Extension:** Create county-history programming and 4-H or homemaker-club curricula from clips about the Ladies Aid, gardening, canning-era foods and community gatherings.
- **Entomology, Plant Pathology, and Nematology:** Use the *blister rust* and *Ribes* tags to recover firsthand memories of the white pine blister rust eradication camps. For background on the disease, see [White Pine Blister Rust and Ribes Species](https://www.umass.edu/agriculture-food-environment/landscape/fact-sheets/white-pine-blister-rust-ribes-species){:target="_blank" rel="noopener"}.

> **Featured clip:** `olson_oscarandhazel_1`, beginning "Oh, I don't know, about…"

### College of Art and Architecture

- **Architecture:** Study vernacular buildings (homestead cabins, depots, Odd Fellows Halls, rural schoolhouses) through residents' descriptions of how the spaces were built and used.
- **Student Design Center:** Run a studio project on adaptive reuse of historic structures, using oral history accounts as the design brief (for example, Spring Valley School or a railroad depot).
- **Design and Environments:** Examine the company-town layout of Potlatch and nearby mill towns through residents' lived experience.

> **Featured clip:** `gamble_wj_2`, beginning "I've heard of Italians also in the area working out there…"

### College of Business and Economics

- **Agricultural Economics and Rural Sociology:** Trace how families financed farms. Use the *homestead*, *mortgage*, *debt* and *loan* tags alongside references to local banks (Moscow State Bank, First Bank of Troy, Bank of Juliaetta) to study rural credit and hardship.
- **Business:** Write case studies on entrepreneurship, from large firms (Weyerhaeuser, Potlatch Lumber) to small "gyppo" logging contractors and immigrant merchants such as Jake Rosenstein.

> **Featured clip:** `anderson_axel_2`, beginning "When I first come out here, you know…"

### College of Education, Health and Human Sciences

- **Curriculum and Instruction:** *School* (7,172 mentions) and *teacher* (1,051 mentions) are among the collection's largest tags. Use them to study one-room school pedagogy, recitations, Literaries and Debates.
- **Idaho Center on Disabilities and Human Development:** Investigate how rural communities accommodated disability, using the *infantile paralysis*, *injury* and *special education* tags.
- **Center for ETHICS:** Explore early community sports (basketball, football, shinny, athletics) for insight into sportsmanship and the role of sport in rural identity.

> **Featured clip:** `clark_jandmarie_1`, beginning "What about the relation to Potlatch in town?"

### College of Engineering

- **Center for Ecohydraulics Research:** Use references to flumes, booms, the St. Joe Boom, log jams, steelhead and Dworshak Dam to document historic river conditions and log drives.
- **Mechanical Engineering:** Document how steam engines, threshing machines, separators, Model Ts and early chainsaws were operated and repaired in the field.
- **Chemical and Biological Engineering:** Examine folk chemistry: moonshine distillation (252 mentions), bootlegging, lard, vinegar and cider.

> **Featured clip:** `groseclose_edwardanddixie_2`, beginning "Well, talking about the good and not so good…"

### College of Law and University of Idaho Law Library

- Research legal history topics such as Prohibition enforcement (*moonshine*, *bootleg*, *jail*, *trial*), IWW prosecutions and martial law, homestead claims and water rights.
- The Law Library could build a research guide linking the recordings to related court records.

> **Featured clip:** `utt_emmettandanna_2`, beginning "What do you know about the strike that happened here?"

### College of Letters, Arts and Social Sciences

- **Culture, Society and Justice:** Study ethnic relations and exclusion using the *Chinese*, *Eastern European*, *Romani* and *Klan* tags, including how slurs (*Bohunk*, *Hunk*) reveal local hierarchies.
- **Psychology and Communication:** Study autobiographical memory and how narrators reconstruct their childhoods, or analyze gossip and information networks on party lines.
- **Lionel Hampton School of Music:** Reconstruct play-party songs and dance music (Skip to My Lou, Miller Boy, the Virginia Reel, quadrilles, fiddle, mandolin).

> **Featured clip:** `tribble_hershiel_2`, beginning "Were there other kinds of entertainment…"

### College of Natural Resources

- **Idaho Fire Institute for Research and Education:** The collection has no *fire* tag, so this topic needs a full-text transcript search. Related tags (*logging*, *clear cutting*, *drought*, *timber stand*) are a good place to start, especially for memories of the 1910 fires.
- **Policy Analysis Group:** Analyze how shifts in timber ownership and policy affected mill-town economies over time.
- **Idaho Cooperative Fish and Wildlife Research Unit:** Use accounts of salmon, trout and steelhead as qualitative abundance data from before Dworshak Dam.

> **Featured clip:** `crocker_lester_1`, beginning "When you fished around here did you would you…"

### College of Science

- **Biological Sciences:** Use the Flora & Fauna tag list (more than 60 species) as a historical record of species presence around Latah County.
- **Chemistry:** Examine assaying, smelting and the flotation process in mining, alongside household chemistry such as soap and lard making.

> **Featured clip:** `olson_carl_3`, beginning "Can you tell me what Bob was like, your brother, that taught you so much…"

### Office of Research and Economic Development

- **Aquaculture Research Institute:** Use memories of trout, salmon and steelhead fishing as context for native fish restoration.
- **Idaho INBRE:** Study historical epidemiology through accounts of TB, diphtheria, scarlet fever, smallpox, typhoid and flu, including the 1918 pandemic.
- **Idaho Geological Survey:** Use the mining and prospecting tags (Mizpah Mine, Luella Mine, placer mining) to help locate and interpret historic mine sites.

> **Featured clip:** `sanderson_byers_1`, beginning "They just found the ore right on the ground?"

</details>

<details class="section" markdown="1">
<summary><h2 id="resources">Next Steps and Resources</h2></summary>

- [Adobe Premiere Transcript Workshop](https://aweymo-ui.github.io/premiere_transcripts/){:target="_blank" rel="noopener"}
    - Learn how to generate transcripts from your own recordings.
- [The Studio](https://www.lib.uidaho.edu/studio/){:target="_blank" rel="noopener"}
    - The library's space for audio, video and digital media production.
- [University of Idaho oral history holdings in Archives West](https://archiveswest.orbiscascade.org/search.php?q=oral+history&r=idu){:target="_blank" rel="noopener"}
    - Many oral history recordings haven't been digitized yet. Contact Special Collections and Archives to make an appointment to listen to them.

</details>

<details class="section" markdown="1">
<summary><h2 id="author">Author</h2></summary>

[Andrew Weymouth](https://aweymo.github.io/base/){:target="_blank" rel="noopener"} is the Digital Initiatives Librarian in the Center for Digital Inquiry and Learning (CDIL) at the University of Idaho Library. He uses static web technology to curate the institution's special collections and partners with faculty and students on custom fellowship projects. He also develops digital tools and workflows for transcription, tagging and image processing that make the university's media, text and visual resources easier for researchers to find.

</details>

------

{% include template/credits.html %}

<script>
  // Open a collapsed section when its nav link (or a #hash URL) targets it
  function openTargetSection() {
    var el = document.getElementById(decodeURIComponent(location.hash.slice(1)));
    if (el) {
      var d = el.closest('details');
      if (d) d.open = true;
    }
  }
  window.addEventListener('hashchange', openTargetSection);
  openTargetSection();
</script>