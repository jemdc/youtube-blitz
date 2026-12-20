# Topic research and competition checks

## When asked to "research N topics"
1. **Load the profile.** Use its genre, audience, region, language, past episodes and banned topics. Check today's date: timely hooks must be real and in the future.
2. **Generate more candidates than you need** (about two to three times N), then cut. A good candidate has:
   - a **hidden system**: something everyday that works in a way most people never think about;
   - a **counter-intuitive twist** or myth to correct;
   - ideally a **timely hook**: a date, anniversary, holiday, rule change or event 2 to 6 weeks out, in the audience's region;
   - a fit with the channel's positioning, format and tone.
3. **Verify the core facts** with web searches before pitching. Drop any topic whose central claim you can't source (see sources-and-fact-checking.md).
4. **Run a competition check on every topic you pitch** (below) and give it a 🟢/🟡/🔴 rating.
5. **Write each pitch** with:
   - **Working title**
   - **Hook:** the question the first 10 seconds will raise
   - **Twist:** the surprising payoff
   - **Why people care:** relevance, emotion or practical value
   - **Why now:** the timely hook and suggested publish window, if any
   - **Competition:** rating plus real numbers (top results: channel, views, age)
   - **Our angle:** what makes this channel's version different
   - **Fact confidence:** strong / needs care, with the weakest claim named
6. **End with a recommendation:** which topic to make first and why. If a strong unused topic from an earlier round beats the new batch, say so.

Be honest. If most candidates are 🔴, say the niche is crowded and suggest a better direction rather than padding the list.

## Competition check: how to search
Search 1 to 2 phrasings a viewer would actually type (not your working title). Record, for the top 10 to 20 results: title, channel, view count, upload age, and whether it looks like a low-effort AI clone.

Use whichever of these your environment supports, in this order:

1. **A browser tool.** Open `https://www.youtube.com/results?search_query=<terms>` (URL-encoded), wait a few seconds, then run JavaScript that walks `window.ytInitialData` and collects `videoRenderer` entries (title, channel, view count text, published time text) and `lockupViewModel` entries. Parsing `ytInitialData` is usually more reliable than scraping the page, which can return zero results. YouTube changes this structure from time to time: if the keys are missing, fall back to reading the visible results.
2. **The YouTube Data API**, only if the user has already set up a tool or connector for it. Never ask them to paste an API key into the chat.
3. **Web search** for the phrasing plus "YouTube". This shows the big incumbents but misses small recent uploads, so say that the check is partial and lower your confidence.

If none of these is available, say so and give the rating as "unchecked" rather than guessing.

## Rating rules
- 🟢 **Open:** few relevant videos, or only old ones (2+ years), with room for a fresh angle.
- 🟡 **Contested:** big incumbents exist but are old; or only low-view clones exist; or the topic is fine only with a clearly different angle (name it).
- 🔴 **Avoid:** recent (under about 12 months) multi-million-view videos from major channels on the same angle; or a flood of recent AI-generated clones.

**Lessons learned:**
- Many uploads in the last 1 to 3 months, each with 0 to 100 views, usually AI clones, means the topic is already saturated. Treat it as a red flag, not an opportunity.
- Big evergreen explainer channels with millions of views on a topic are hard to beat unless the angle is truly new (a newer fact, a local angle, a narrower question, a different format).
- A strong timely hook can lift a 🟡 topic, but not a 🔴 one.
