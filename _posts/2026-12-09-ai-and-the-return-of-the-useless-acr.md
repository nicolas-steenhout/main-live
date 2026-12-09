---
layout: post
title: AI and the return of the useless ACR
summary: I'm concerned that companies will use AI to write accessibility reports based entirely on automated testing. Automated tools miss a lot of accessibility problems, and AI can make a convincing case that a product is accessible without anyone having checked whether it is. Before you buy software, ask the vendor to show you how they tested it and involve disabled people in testing it yourself.

excerpt: AI can write a convincing accessibility report based on automated testing, without anyone having checked whether disabled people can actually use the product.
---
I've recently reviewed two Accessibility Conformance Reports (ACRs) that left me wondering whether we're about to repeat some of the mistakes we made years ago.

<figure>
    <img src="/img/ai-acr-checklist.jpg" alt="A person uses a stylus to tick the last of four hand-drawn checkboxes on a tablet.">
    <figcaption>Photo by <a href="https://unsplash.com/@jakubzerdzicki">Jakub Żerdzicki</a> on <a href="https://unsplash.com/photos/a-hand-marks-off-items-on-a-checklist-yKnIbJV0RbY">Unsplash</a>
</figcaption>
</figure>

I've recently reviewed two Accessibility Conformance Reports (ACRs) that left me wondering whether we're about to repeat some of the mistakes we made years ago.

Both reports mentioned automated accessibility testing using scripted browsers. Neither mentioned any manual or functional testing performed by an accessibility subject matter expert. There was no indication of which browsers were used, let alone which screen readers or other assistive technologies.

The language used in the “Remarks and Explanations” column against individual success criteria in both reports gave me the distinct impression that someone had used artificial intelligence (AI) to complete them. I'm concerned that organizations being asked to produce an ACR will increasingly turn to AI without understanding what's involved in producing one.

## A bit of history

There was a time when someone within an organization would be told they needed to produce a VPAT. That person often had very little understanding of accessibility, or what was involved in completing the document.

For those unfamiliar with the terminology, VPAT stands for Voluntary Product Accessibility Template. The completed document is an Accessibility Conformance Report.

You have to indicate how well your product meets individual accessibility requirements when filling out the VPAT. These requirements include the success criteria in the Web Content Accessibility Guidelines (WCAG), or the requirements of other standards used for the evaluation.

A lot of folks would go down the list of success criteria and select “Supports” because, well, it looks good!

We ended up with so many of these useless documents that many organizations started insisting their vendors provide them with an ACR produced by a reputable accessibility consultancy. There was a reasonable expectation that someone who knew what they were doing had actually evaluated the product before completing the document.

## How did you establish that?

One of the two ACRs I mentioned earlier indicated “Supports” for [Success Criterion 1.2.3, Audio Description or Media Alternative (Prerecorded)](https://www.w3.org/WAI/WCAG22/Understanding/audio-description-or-media-alternative-prerecorded.html).

There was a video on the homepage of the site. The video player had an accessible button to turn on audio description. I turned it on and watched the video.

In a roughly three-minute video that relied heavily on visuals to convey information, there were a few very brief instances of audio description. A blind person would have missed a significant proportion of the information conveyed visually. There was no descriptive transcript available either.

The only testing described in the ACR was automated testing using scripted browsers. We can write a script to check for the presence of an audio description button. We can also check that the button works. How does that script establish whether the audio description conveys the information presented visually in the video?

## The limitations of automated testing

You haven't established that your product meets a particular success criterion if your automated accessibility testing tool doesn't identify any failures against that criterion. For that matter, your automated testing tool may not have performed a single test against that criterion! It's quite a leap to go from there to stating that your product supports that success criterion.

The definition of “Supports” in the VPAT does include the words “without known defects”. It's easy to have no known defects when you haven't looked for them. You still have to establish that there's at least one way of using the functionality that meets the criterion.

<div class="inline-quote">
Producing an ACR based exclusively on automated testing is purely a conformance checkbox ticking exercise. It's a waste of your time producing it and a waste of my time reviewing it.
</div>

I expect someone in your organization to be able to explain to me how you established conformance with a particular success criterion. Nobody can stand behind the claims you've made in your ACR if the best answer anyone can give me is “Our automated testing tool didn't flag anything”.

The Information Technology Industry Council (ITI) produces the VPAT. In their [training material for people reviewing ACRs (PDF, slides 10 to 12)](https://portal.itic.org/documents/accessibility/VPATModule8_ReadersEvaluators.pdf#page=10), they state that automated testing can only identify approximately 25% to 29% of accessibility violations. That's probably overly conservative. But even a 40% or 50% limit is far from acceptable. I think they're being a bit conservative with those numbers. But let's be generous and say automated testing can identify 50% of accessibility issues. I'm having a hard time understanding how anyone would consider missing half the accessibility issues in their product acceptable. ITI also state that an ACR based exclusively on automated testing will be inaccurate.

ITI tells readers that an ACR should raise red flags when it doesn't mention manual testing or the use of assistive technologies. They suggest checking whether disabled people were among the testers.

Both of the ACRs I mentioned earlier raised those red flags.

## Getting AI to complete your VPAT

Let's say you've just been asked to produce an ACR for the first time. You download the appropriate VPAT, upload it to your favourite AI tool along with the results of an automated accessibility scan of your application, and ask it to complete the document.

You may well be pleased with the results. The AI has gone to the trouble of filling out the “Remarks and Explanations” column for each success criterion, using all the appropriate accessibility terminology.

You could submit that document to a prospective client in good faith, convinced you'd done everything required of you. The same lack of accessibility knowledge that prevents you from completing an ACR yourself may prevent you from recognizing where the AI got it wrong.

We've now got a machine running automated accessibility tests and another machine writing a report based on the results of those tests. It's entirely possible to go through this whole exercise without a single human being having looked at the product to assess its accessibility.

<div class="inline-quote">
We used to have a problem with people completing ACRs who knew very little about accessibility. We appear to be solving that problem by getting rid of the people.
</div>

## A convincing explanation

Take [WCAG Success Criterion 1.1.1, Non-text Content](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content.html), for example.

Your company's annual report might contain a graph with the alternative text “Bar graph showing quarterly sales for 2026”.

That's an accurate description of the image. It tells us absolutely nothing about how well your company did that year. I suspect your shareholders would be interested in knowing that sales dropped by 40% in the last quarter of the year. Blind shareholders might also appreciate having access to that information, particularly if it's only available in the graph.

An automated accessibility testing tool can establish that the image has an alt attribute. AI could easily produce a statement along the lines of:

> All informative images within the application have meaningful alternative text that conveys the same information as the image. Complex images, including charts and graphs, are accompanied by detailed text descriptions of the data presented.

That's a pretty good explanation of how the application meets that particular success criterion. It's also complete rubbish in the case of the example graph.

The AI could accurately report every single accessibility issue identified by your automated testing tool and still produce an inaccurate ACR. One of my concerns is what it puts in the document against all the success criteria your automated testing tool couldn't evaluate.

An empty “Remarks and Explanations” column used to tell me I needed to have a chat with the vendor. With AI completing ACRs, some of the warning signs I've relied on over the years to identify poorly completed reports are going to disappear.

I may now have to spend hours evaluating your application myself to establish how much of what you've told me in your ACR is accurate.

## And what happens to the vendors who do the work?

Suppose you spend several thousand dollars having a thorough accessibility audit of your application completed, including manual and functional testing with assistive technologies. You spend considerably more fixing the accessibility issues identified during the audit. Your ACR documents the handful of outstanding issues you're still working on.

Your competitor spends an afternoon with an AI tool and produces an ACR that accurately documents the few issues identified by their automated accessibility testing tool. The rest of the document is full of convincing explanations of how their application meets the remaining success criteria.

Your competitor could have fewer accessibility issues documented in their ACR simply because they did less testing.

Which of you looks better on paper?

I also wonder how long it'll take before organizations lose confidence in the accuracy of any ACR they receive, including yours.

## For those of you purchasing software

Your organization might purchase a new human resources application, having reviewed the vendor's ACR as part of the procurement process. The ACR indicates “Supports” for [Success Criterion 2.1.1, Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html).

Six months later, a blind employee discovers they can't complete their annual self-evaluation because the rating scales can only be operated with a mouse. Someone suggests they get a colleague to help them complete it.

Think about the last self-evaluation you completed. How comfortable would you have been discussing some of the things you wrote with a colleague? We'd be asking a blind employee to give up some of their privacy because we purchased an application that doesn't do what the vendor told us it did.

I'd encourage you to ask your vendors the following questions:

* Who evaluated the product?
* Which parts of the application did they evaluate?
* What manual testing did they perform?
* Which combinations of browsers and assistive technologies did they use?

Then pick a couple of success criteria and ask them to show you how they arrived at “Supports”. Ask to see the results of the tests they performed against those criteria.

Get access to the application and do some testing of your own. Better yet, involve some of the disabled people who'll be expected to use the application in that testing, before you've committed to purchasing it.

Years ago, someone who knew very little about accessibility could go down the list of success criteria and write “Supports” against every one of them. Now they can get AI to write a convincing explanation of why their product supports each of those success criteria.

I suspect we're going to miss the days when all they wrote was “Supports”.