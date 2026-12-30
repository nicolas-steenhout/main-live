---
layout: post
title: "Introduction to screen readers for accessibility testing"
summary: "Screen readers are programs that speak what is on a screen, or show it in braille. Many blind people use them. I explain what they are and who uses them. I also explain how you can use one to test a website or app."
excerpt: "Screen readers: What they are, how they are used, and how you can use them for testing."
---
Ensuring that what we build works well for blind folks is an important aspect of web accessibility work. That means that what we build must work for screen readers since a majority of blind folks rely on screen readers to access digital content. And the only way to be sure it’ll work for screen reader users is testing our sites and apps with a screen reader.

## Table of contents

1. [What are screen readers?](#what-are-screen-readers)
2. [Who uses screen readers?](#who-uses-screen-readers)
3. [Screen reader list](#screen-reader-list)
4. [Screen reader demonstration](#screen-reader-demonstration)
5. [Video transcript](#video-demonstration-transcript)
6. [Screen reader output](#screen-reader-output)
7. [Screen readers and browsers combinations](#screen-reader-and-browser-combination)
8. [Screen reader tutorials](#screen-reader-use-tutorials)
9. [Using a screen reader for testing](#using-a-screen-reader-for-testing)
10. [Next steps?](#next-step)

## What are screen readers?

Screen readers are a type of assistive technology. A screen reader is a program, an application, that allows people to "read the screen". They do a lot more than just reading what's on the screen though. Someone who has no or little sight can use a screen reader to:

- Log in to a device
- Start or stop different applications
- Create, save, modify documents
- Use the web
- Etc.

## Who uses screen readers?

Most people who rely or use screen readers are people with now or low vision. We cannot assume that only people who have no sight use screen readers. This has an impact on overall implementation of elements on a page. For example, using visually hidden text may work well for blind screen reader users. But may confuse screen reader users who have some sight.

## Screen reader list

There are only a handful of screen readers.

- [JAWS](https://www.freedomscientific.com/products/software/jaws/). Windows based. Relatively expensive. According to surveys, still the most used screen reader on Windows. There is a free 40-minutes demo mode, but the user agreement specifically forbids using the demo for accessibility testing.
- [NVDA](https://www.nvaccess.org/). Windows based. Free, open source.
- VoiceOver. MacOS and iOS based. Free. Comes with the operating system. iOS version is the most used screen reader on mobile.
- TalkBack. Android based. Free. Comes with the operating system.
- Narrator. Windows based. Comes as part of the accessibility features of Windows. Do not use it for testing - it is not a greatly reliable screen reader yet. It is used by few blind folks.
- ChromeVox. Avoid this application. It will NOT give you the expected results.
- Orca. For Linux/Ubuntu.

## Screen reader demonstration

I'll show you a few things to look at when using a screen reader to test for accessibility. This video is 12 minutes long.

<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/I_r0OUILvVc" title="YouTube video player" allowfullscreen></iframe>

<details id="video-demonstration-transcript">
    <summary><h3>Video Transcript</h3></summary>
    <p><strong>Nic</strong><br>
Hi, I'm going to demonstrate how you can use a screen reader to understand a page, navigate a page, and interact with some of the elements on a page. First, I should say I'm not blind. I don't use screen readers on a daily basis to function on the web. But I've been using screen readers for a very long time. And I've spoken to a lot of blind screen reader users, so my fluency is not as good as theirs. But I have enough an idea to tell you about how you can use this tool to test your your web apps, your websites, your workflows for accessibility. I'm using Safari browser, and I'm using VoiceOver screen reader for this demonstration. Each screen reader is slightly different. But in the context of a demonstration to introduce you to concepts, it doesn't matter if the keystrokes are not the same. Or if what is being exposed to you through the screen reader is not exactly the same. Because there are differences between voiceover and NVDA and jaws and other screen readers. sighted users will look at a page and without really thinking about it just at a glance, we can build a mental map of what's on the page, we see where the different blocks of contents are, we see big text, so we assume that's headings. But if you're blind, and you don't have sighted to the affordance, you can't do it quite the same way. There are tools built into screen readers that allow you to do that. And I'm going to talk to you as a first step about these tools. And voiceover it's called the Rotor. And it will allow you to list the headings on a page, the form elements on a page, the landmarks and the links and other elements to understand what's on the page and how the contents relate to each other. So let me start the Rotor.</p>

    <p><strong>Nic</strong><br>
First thing we see here is the headings. And if we're looking at this, we have a series of text, and they're all preceded by a number. So that informs us what level the headings at and what are the headings, I'm going to use the keyboard because you should really use a keyboard and not a mouse to navigate this.</p>

    <p><strong>VoiceOver</strong><br>
[gibberish]</p>

    <p><strong>Nic</strong><br>
I think I've less the screen reader going quite fast.</p>

    <p><strong>VoiceOver</strong><br>
[gibberish]</p>

    <p><strong>Nic</strong><br>
Yeah, so this is a very fast speech rate. Let me change that for a second. And it will be easier.</p>

    <p><strong>VoiceOver</strong><br>
[gibberish] 45.</p>

    <p><strong>Nic</strong><br>
So I brought it down from 90</p>

    <p><strong>VoiceOver</strong><br>
Safari home vertical.</p>

    <p><strong>Nic</strong><br>
Because it's going to be easier to follow for the purpose of the demonstration, you should know that a lot of screen reader users will listen to pages really, really fast. Faster than you and I are comfortable with. But that's okay, because that's the tool they use every day. So let's go back to the Rotor for second</p>

    <p><strong>VoiceOver</strong><br>
Headings menu.</p>

    <p><strong>Nic</strong><br>
So we have a headings menu, we have the different headings that I'm going to navigate</p>

    <p><strong>VoiceOver</strong><br>
heading level one WCAG Web Accessibility Initiative home.</p>

    <p><strong>Nic</strong><br>
So it's telling us the first heading on the page is a heading level one. And it's basically giving us the title of the page. This is good. If we keep navigating,</p>

    <p><strong>VoiceOver</strong><br>
heading level two, making the web accessible.</p>

    <p><strong>Nic</strong><br>
The first heading under the heading level one is a heading level two. So it means we're starting a new section within that overarching place. So next one would be heading level</p>

    <p><strong>VoiceOver</strong><br>
three, W three C,</p>

    <p><strong>Nic</strong><br>
Heading level three,</p>

    <p><strong>VoiceOver</strong><br>
heading level three W AI, heading level three you.</p>

    <p><strong>Nic</strong><br>
So we have three heading level three is under the heading level two. So as we're building this mental map, we're starting to understand that there's a section called making the web accessible. And under that section, we have three different subsections. If we keep going</p>

    <p><strong>VoiceOver</strong><br>
heading level two items, Space News.</p>

    <p><strong>Nic</strong><br>
So we have a heading level two item called news. I'm not too sure why it says two items. This is something I would have to look at. If I were doing actual testing. I would look at this. I would say this doesn't seem right. And then I would investigate why it's happening. We can also look at ...</p>

    <p><strong>VoiceOver</strong><br>
links menu</p>

    <p><strong>Nic</strong><br>
...links on a page. There's a whole All bunch of links here. And that's fine. Because each link has clear text, there's nothing like a whole bunch of read more, or click here or download PDF. So each link is clear and easy to understand as you're navigating through through these different links on a page. So for example,</p>

    <p><strong>VoiceOver</strong><br>
link, skip to content, link, change text size, or colors, Link, all translations visited link image, W3C.</p>

    <p><strong>Nic</strong><br>
So we had the first few elements that was telling us this is the link, the latest element is telling us it's a visited link. So we actually know we've been there before this is, this is really good information. I won't go through the entire list because it's not necessary. But let me show you other aspects of using these list of links, headings,</p>

    <p><strong>VoiceOver</strong><br>
Windospots menu,</p>

    <p><strong>Nic</strong><br>
Windows spots, you don't have to worry about this for basic accessibility testing. So you can skip that</p>

    <p><strong>VoiceOver</strong><br>
frames menu.</p>

    <p><strong>Nic</strong><br>
Video frames, frames, it's the same thing for basic accessibility testing, you probably don't want to worry about that too much</p>

    <p><strong>VoiceOver</strong><br>
landmarks menu.</p>

    <p><strong>Nic</strong><br>
Landmarks, on the other hand, those are really important. They allow us to, again, build this mental map of what elements are on a page, it's important to name the elements properly. So we want discernible text, especially if you have elements like two or three navigation landmarks on a page, we want to associate a label or discernible text. So we know that one might be the main navigation might be the footer menu, and so on and so forth.</p>

    <p><strong>VoiceOver</strong><br>
Form Controls menu</p>

    <p><strong>Nic</strong><br>
We can also look at the different form controls on a page. So obviously, this page doesn't have very many. But if we had more forms or a big form, it would be useful to be able to go straight to a different element,</p>

    <p><strong>VoiceOver</strong><br>
landmarks menu, Form Settings menu.</p>

    <p><strong>Nic</strong><br>
So we're back to our headings menu. This functionality is good not only to understand what's on the page, but also to get to what's on the page. So let's see, I remember we had news, so I'm going to navigate by heading to where the News's are</p>

    <p><strong>VoiceOver</strong><br>
heading level one W heading level two, making the weather heading level three, W three C, heading level three W AI. Heading level three, you heading level two items, Space News.</p>

    <p><strong>Nic</strong><br>
Okay, so we have news, if I use the Enter key, it's going to actually bring me straight to that item.</p>

    <p><strong>VoiceOver</strong><br>
Heading level two items, Space News, you are currently on a heading level two.</p>

    <p><strong>Nic</strong><br>
So it's telling me where I'm at. It's telling me what the element is. So that was one way to navigate the page. Using Rotor. We can also use keyboard shortcuts to get to all kinds of different headings or links on a page. So in voiceover, if I use keyboard shortcuts, I can go straight to the next heading.</p>

    <p><strong>VoiceOver</strong><br>
Heading level three cognitive accessibility design patterns, no user interface, you are currently on a heading level three.</p>

    <p><strong>Nic</strong><br>
So I know it's a heading level three, I just left a heading level two. So it's telling me it's a block of content under the news. But this doesn't interest me. So I'm going to move to the next heading level.</p>

    <p><strong>VoiceOver</strong><br>
Heading level three updated resource designer modules and curriculum web accessibility. You are currently on a heading level three.</p>

    <p><strong>Nic</strong><br>
So I know it's a heading level three. So I'm still under the same news section. This is interesting, I can start exploring that I could use keyboard shortcuts to navigate, word by word sentence by sentence line by line. But let me get it to read everything from this point on.</p>

    <p><strong>VoiceOver</strong><br>
heading level three updated resource designer modules and curriculum web accessibility February 10 2022. New designer modules are now published in the link curriculum web accessibility. This curriculum provides a framework for creating courses on digital accessibility for including accessibility and other courses. And</p>

    <p><strong>Nic</strong><br>
now, I've stopped it manually, you can always do that in any of the screen readers in voiceover, you use the CTRL key and it pauses the speech, you don't have to wait until it's done reading everything. So we've read some information we know there's there's a couple of links of interest in there. So I can go to a link using a shortcut</p>

    <p><strong>VoiceOver</strong><br>
designer Modules link.</p>

    <p><strong>Nic</strong><br>
Or I can go back to just using the tab keys to go from one interactive element to the next. In this case, I'm using Shift Tab to get to the previous element,</p>

    <p><strong>VoiceOver</strong><br>
Link curricula and web accessibility. You are currently on a link to click this link press Control option space</p>

    <p><strong>Nic</strong><br>
So Here, it's saying, Here's the link. And this is how you interact with the link. So if I use the CTRL option space, it would bring me to the next page that is a link from curricula on web accessibility. This is where using links and buttons appropriately is important because you have expected behaviors, if it's a link, it's going somewhere, if it's a button, it's doing something. So it's important to understand that what we mark up will actually influence the decision of the screen reader user as to what they expect and what they're going to do with this. Let's look at the forms menu</p>

    <p><strong>VoiceOver</strong><br>
form controls menu.</p>

    <p><strong>Nic</strong><br>
So we have form controls. Let's try and look</p>

    <p><strong>VoiceOver</strong><br>
search search text field search.</p>

    <p><strong>Nic</strong><br>
So I'm going to jump to that</p>

    <p><strong>VoiceOver</strong><br>
search search text field search search. You are currently on a text field to enter text in this field type.</p>

    <p><strong>Nic</strong><br>
So here we have a text input, it's telling me what to do with it, type what you want in the field. So let's try</p>

    <p><strong>VoiceOver</strong><br>
s c r e e n r e a d e r reader.</p>

    <p><strong>Nic</strong><br>
So I'm typing screen reader going to navigate to the submit button,</p>

    <p><strong>VoiceOver</strong><br>
submit search button, you are currently on a button to click this button, press Control option space.</p>

    <p><strong>Nic</strong><br>
And it's telling me how to interact with it. This is really a quick overview of how you can use a screen reader to get a feel if your page is actually working for screen reader users. As I said, it's a quick high level demonstration. It's not going to get you to an expert level. But you can do that you can practice you can use it more often, and you will become better at it. It's very daunting at first because there's so much to learn, but it's so important to do that. Thank you. Please do feel free to reach me and ask questions if you have questions.</p>
</details>

## Screen reader output

Given that the point of a screen reader is to speak what is on the screen, the primary output of a screen reader is not visual. There are two main outputs: Audio or tactile.

### Audio output

This is the main way screen readers output information. Screen reader users either use the computer's speakers, or headphones.

### Tactile output

This is done via a refreshable braille display. A series of plastic pins can be raised or lowered to create different letters, according to the Braille alphabet. Braille displays typically show between 40 and 80 characters. They are quite expensive - an 80 character display can cost up to US$15,000!

### Visual output

With JAWS, NVDA, and VoiceOver (MacOS), you can set a preference that will show the spoken output as written words in a modal window on your monitor. While this feature can be extremely useful for sighted users doing testing, it should not be relied as the only output method for testing.

## Screen reader and browser combination

Screen readers work better with certain browsers. If you use the "wrong" browser with a specific screen reader, you are likely to come across false positives, or false negatives. You will not get the expected results.

You do not need to test the same page using all the screen readers in all the browsers.

- NVDA - Test NVDA in either Firefox or Chrome.
- VoiceOver (MacOS and iOS) - Test VoiceOver in Safari.
- TalkBack - Chrome

Things change and improve all the time. For example, VoiceOver support with Firefox is better in 2022 than it was in 2020. But unless you are an expert screen reader user, you aren't likely to know if the problem you found is due to poor markup on the page or poor browser support for the screen reader you are using.

## Screen reader use tutorials

Screen readers are complex applications that require a certain level of proficiency. Many keyboard shortcuts are used to interact with screen readers. And these shortcuts vary from one screen reader to the next.

Note: Using the tab key only takes you to interactive elements. There are other ways to reach non-interactive content than using tab key.

The nonprofit WebAIM prepared some excellent "getting started" tutorials.

### NVDA

See [https://webaim.org/articles/NVDA/](https://webaim.org/articles/NVDA/)

### VoiceOver

See [https://webaim.org/articles/voiceover/](https://webaim.org/articles/voiceover/)

## Using a screen reader for testing

Testing with a screen reader should be one of the last thing you do to test for accessibility in the accessibility testing workflow. You are likely to encounter a lot of problems if some of the basics haven't been done. Functional testing with a screen reader is intended to catch the issues that haven't been identified and addressed during automated and manual testing.

Do not use your mouse during screen reader testing. Rely on your keyboard and screen reader keyboard shortcuts only.

Some of the items you want to check with a screen reader include:

- Are all the interactive elements reachable using a screen reader?
- Are all the interactive elements announced with text that makes sense?
- Are all the informative images providing clear and concise alternate text?
- Are dynamic changes on a page announced by the screen reader?
- Is the reading order of the page logical?
- Is the heading structure clear and logical and representative of the page's content?

## Next step?

Grab NVDA if you're on Windows. Fire up VoiceOver if you're on MacOS. Start playing with the screen reader and explore a page you're familiar with. Or go to the [Web Accessibility Initiative](https://www.w3.org/WAI/) page (WAI) that I used for the video demonstration. You are less likely to encounter problems using a page like the WAI one as it is free of accessibility defects.

The more you use a screen reader, the easier it gets to use a screen reader!
