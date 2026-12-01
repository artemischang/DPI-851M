# DDF Funders Network

**Live page:** [DDF Funders Network](https://artemischang.github.io/DPI-851M/assignment-3/ddf_funders_network.html)

**How Claude built this:** [How Claude built this network visualization?](https://artemischang.github.io/DPI-851M/assignment-3/how-claude-built-this.html)

## AI statement

### Software tools

I used Claude (Anthropic) for the whole project: researching the funders, building the spreadsheet, and writing the code for the interactive network visualization. I reviewed and tested the results in my own browser and directed every design change.

### Key prompts

The full conversation is on the "How Claude built this network visualization?" page, linked above and at the bottom of the visualization. These are the three prompts that mattered most.

**1. The core design**

> Create a simple network visualization of the funders DDF has worked together with on programs. Make the nodes funders, edges the size of the funding, and the layout spring. Keep it the style minimalist.

This prompt set the core design, and I wanted the core design to be what the assignment is looking for. I wrote it after studying an example visualization of DDF's funders ([ddf-constellation.vercel.app](https://ddf-constellation.vercel.app)). It taught me what a clear funder network should show. I borrowed the ideas of funders as nodes, funding as lines, and a spring layout, and used the example's legend as a model. Everything after this prompt refined that core.

**2. Fixing the laptop view**

> On my laptop it looks like this in browser, some words are cut at the edge and the entire thing is too big. Add a scale and scale smaller by default.

I opened the visualization on my laptop and found problems that were not visible in Claude's preview: the chart was too big and labels were cut off at the edges. I sent a screenshot, and Claude added zoom controls with +, − and Reset, plus extra margin around the chart. I then asked for the default zoom to return to 100% while keeping the zoom function. This was usability testing on a real screen.

**3. Deciding to remove the program labels**

I went through several versions of colored program names, such as "Arts" and "Environment", written next to each cluster. I first asked Claude to make them easier to read, then to move them outside the clusters ("can they go a bit further out? they still overlap"), and finally to delete them.

I tried many placements. Placed on top of the clusters, they blocked the funder names and the lines, so they hurt readability. Pushed out to the edges, they drifted far from what they described and stopped being meaningful. So I decided to remove them completely. Program names are still shown in the legend, in the info box on the right, and in the hover text.

This was my design decision, not Claude's. It reflects my judgment that a clear chart matters more than extra labels.

### How I verified accuracy and usability

- Claude checked the DDF program names against [dorisduke.org](https://www.dorisduke.org/) and told me which names it could not find on DDF's site.
- Claude flagged where its data was weak. Endowment figures were found for only 10 of 46 funders and the sources disagreed, so the other funders show as dashed dots.
- Funding amounts were not published for several programs, so line thickness shows program size, not each funder's gift.
- I tested the page in my browser on my laptop, found layout problems and had them fixed.
- I clicked through 4 of the funder website links. The rest were not individually checked, so a few may be wrong.
