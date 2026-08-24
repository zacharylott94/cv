---
layout: post
title: Keeping Track of Merchandise Parts
date: 2026-08-24
tags: Continuous-Improvement
---
Over my tenure at a Habitat for Humanity chapter working in one of their ReStores, I have had the pleasure to drive many improvements to the storefront and practices. One of these improvements was how we processed incoming bed donations into the store.

# The Problem

At first, we didn't really have any fixed process for labeling beds. I'm not even sure if we did label parts or if we just tried to keep bed pieces next to each other. This led to many problems, the biggest of which was not knowing which pieces went to which bed. We ended up with many spare parts that didn't go with anything, likely to the detriment of our customers.

My first attempt at a concrete process involved just naming and numbering the parts of the bed. A new bed would come in, and we would label it something like "Judy 1/4", "Judy 2/4", etc. for each part to the bed. This worked out fine for the most part, but we ran into two problems: Associates would have to come up with a name on the spot, and that name had to be unique. We eventually ran into the uniqueness problem, and that meant we got two beds scrambled.

My second attempt at coming up with a process was aimed at solving these two issues. I printed off each letter of the alphabet that looked distinct from any other letter of the alphabet, cut them out into individual pieces of paper, and then laminated them. The idea was that we would have a bowl of letters to label beds with, and if that letter was attached to a bed, it couldn't be reused. Typically, this laminated label would be attached to the headboard of the bed if it had one, and any other parts would have the letter written on a piece of tape and taped to it, "A 2/4", "A 3/4", etc. Associates did not have to think of how to label the bed, and each label was unique. Except, the letters would not always make it back into the bowl for reuse. So, our pool of labels diminished over time, and wasting paper and laminating sheets to replenish them was not something I wanted to do.

# The solution

My last attempt at solving our bed processing problems was aimed at simplifying and standardizing labeling. The first thing that came to mind was some sort of tool that generated unique labels for us. Buying a label maker made no sense. It couldn't generate the unique codes for the labels, and it would be an extra operation expense. My next thought was barcodes. Barcodes are ubiquitous in retail and inventory environments after all. Except, we didn't need to scan these labels, and while barcodes offer uniqueness, they offer *too much* uniqueness.

Well, I have a computer science background. What if there were a simple tool that was like a barcode generator, except it did not generate a barcode and the codes weren't as long? Three character alphanumeric codes should be plenty unique for our application. We would never have a hundred beds on hand, and the likelihood of a code collision in that space would thus be very low.

What resulted was [this tool](https://zacharylott94.github.io/generic-label-sheets/) that you can navigate to right now that generates sheets of unique codes. It was easy to make the tool flexible, so the user can actually specify how long the codes should be and whether they should use numbers, letters, or both.

## How did we use this tool?

We would generate a few hundred codes, maybe three pages worth, and print them out. Those pages lived on a clipboard next to a marker, masking tape, and zip ties. When a bed came in, an associate would grab the clipboard, tape, marker, and a few zip ties, then process the bed as follows (this was a standardized procedure that I wrote note cards for that lived on the clipboard):

![Clipboard with code sheets]({{site.baseurl}}/assets/20241030_091024.jpg)

1. Bundle any loose parts to the bed that make sense to bundle with the zip ties. These would be things like slats and rails, headboards and footboards.
2. Pick a code from the clipboard that hasn't been marked through.
3. Write that code onto a piece of tape, and place it on the headboard. Mark through the code on the clipboard so that it will not be reused.
4. Count up all of the **bundles** that go to the bed. For example: headboard, footboard, slats, and rails would be four bundles if the slats were bundled separately from the rails, and the headboard and footboard were not bundled. This prevents associates from having to enumerate many individual parts. It was assumed that bundles were never unbundled afterwards.
5. The number of bundles gets written on the headboard near the label, with the headboard being bundle number 1. That would look like "1/4" if there were 4 bundles.
6. Each other bundle gets a piece of masking tape enumerating them "x/y" so that each bundle could be accounted for with ease. Sticking with our 4 bundle example, the footboard could be "2/4", slats "3/4", and rails "4/4". It did not matter what order the bundles were enumerated as long as the headboard was always the first.
7. Finally, on the headboard, a description of each expected bundle was written next to the other information. It would look something like:
   ```
   6R4 1/4
   Headboard, Footboard, Slats, Rails
   ```

# Conclusion

When I left Habitat for Humanity, we were still using this system for processing bed donations. The operation cost for this procedure was five sheets of printer paper and a clipboard for the two years we used this procedure. The masking tape and markers were already being used, and the zipties simplified our bundling process, which we were already doing before this procedure. To this date, they might have finally run out of codes on the clipboard. There are instructions printed on the bottom of the sheets to direct people to the original web tool. 

It is my hope that this system still serves them well.