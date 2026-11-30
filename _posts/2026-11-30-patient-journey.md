---
layout: post
title: Test the patient journey, not just parts of the product
summary: Teams only own parts of a workflow. They only check accessibility for what they own. But to a patient booking, signing in, seeing the doctor, and reading lab results are one experience. Every piece can pass its own check, and a disabled patient can still get stuck on the way from one to the next. This post looks at where those handoffs go wrong and why a vendor's report won't catch them. Then it shows how to test the whole journey, using disabled testers and one person who owns the result.

excerpt: For disabled patients, reading the lab results is part of the visit where the clinician ordered the blood work. Your teams and vendors test that journey in pieces. Here’s how to find the barriers patients encounter between one service and the next.
---
I've been part of discussions where disabled people described their experiences using telehealth services. Someone who uses an on-screen keyboard and a switch kept getting timed out before they could finish a form. Entering text that way takes time. Someone else pointed out that music playing automatically in the virtual waiting room triggered sensory overload for them.

<figure>
    <img src="/img/mind-the-gap.jpg" alt="At an open train door, the carriage floor is nearly a foot above the platform. The platform tiles read MIND THE GAP">
    <figcaption>By WillMcC (Own work), <a href="https://creativecommons.org/licenses/by-sa/3.0" >CC BY-SA 3.0</a>, <a href="https://commons.wikimedia.org/wiki/Special:Redirect/page/4379199">voa Wikimedia</a></figcaption>
</figure>

Another person in the discussion was blind and couldn't read her blood test results. She explained that her screen reader just announced "page one" in the downloaded PDF. She'd booked a telehealth visit online and filled out the intake form. During the call the clinician sent a prescription to her pharmacy and ordered blood work. She'd picked up her medication and been to the lab. She wanted to go over her results before her follow-up and had to ask somebody to read them to her.

You test the parts of an experience you own, but your patients have to get through the whole thing. Some steps take patients from one of your teams to another. Others take them outside your telehealth service altogether. From the patient's point of view, the email from the lab is part of the visit where the clinician ordered the blood work. She shouldn't have to find out who runs the lab portal to get help from you.

## Your teams can miss what happens between their tests

The team working on the video experience can give you a perfectly good demo that starts with a patient in the virtual waiting room. The patient activates the join button and the call starts. But how did the patient get there?

The team working on the scheduling feature can check that the appointment email goes out with the correct link. A patient follows that link a few minutes before the visit and signs in. And then the vendor's sign-in service sends them back to your home page. Somewhere along the way, the system forgot which appointment they came for. The patient has to find the visit again. And the clinician has no way of knowing they're trying to get in. The clinician ends up marking the patient as a no-show.

Your scheduling and video teams each have their own budget, release dates, and tests. The sign-in service comes from a vendor. Everybody involved has a reason for starting their test where they do. The trouble is that neither team's test takes a patient from the appointment email through sign-in to the waiting room.

Choosing a pharmacy is another step that can go wrong between your service and someone else's. A blind patient can't tell which pharmacy is on their street when their screen reader announces the same chain name for every branch on the map. You can confirm that the prescription went through and still have a patient turn up at the wrong location.

## What a conformance report covers and what you owe the patient

I look for the steps the vendor tested when I review an Accessibility Conformance Report (ACR). The report describes how well that product meets accessibility standards. A report on the sign-in service can tell you whether a keyboard user can sign in. You still need to follow the appointment link to see whether that patient can get into the call.

The Web Content Accessibility Guidelines (WCAG) have a requirement for [complete processes](https://www.w3.org/TR/WCAG22/#cc3). Take a provider that claims its booking pages conform to WCAG Level AA. Every web page a patient needs to book that visit has to meet at least Level AA. The sign-in page counts if booking requires it, even when somebody else supplies it.

That requirement applies to the web pages that make up a particular task or workflow. A provider's responsibility for the care they provide extends further. In the US, the Department of Justice explains that under the Americans with Disabilities Act (ADA), healthcare providers cannot discriminate against disabled people on the basis of their disability. And [that prohibition also applies to telehealth](https://www.ada.gov/topics/telehealth/). If your patient tells you her screen reader can't read the lab's PDF, help her get her results in a format she can read.

## Testing the patient journey from booking through lab results

Pick one patient journey to test and name one person at your telehealth service to see it through. Write down what the patient has to do, including the steps that take place outside your platform. Going to the lab for a blood draw belongs on that list. The parts you test are what the patient does on screen before and after the draw.

Pay disabled testers to try the task on their own devices, using the assistive technology they normally use. Use test accounts with made-up patient information and set up the visit so it can't generate a real prescription or lab order.

Give testers the same emails and texts a patient would get, starting with the appointment they book. Giving testers a direct link to the waiting room skips the intake form. You might miss the fact that a patient using a switch needs more time to fill out that intake form.

Carry the task past the call. Give testers the messages a patient would receive, including the pharmacy's notice that a prescription is ready for pickup. For the lab results, use a sample report in the format the lab actually uses. Ask testers to work through these steps using their test accounts.

1. Choose the pharmacy from the map, then use the pickup notice to tell you which location they'd go to.
2. Find a lab location they can get to.
3. Book a time for the blood draw at that location.
4. Follow the link in the results email and sign in to the lab portal.
5. Find their results and read them.

## Working with vendors and tracking gaps in testing

Your sign-in vendor needs to tell you if it changes where it sends patients after they sign in. Write that into the contract. Share the test with the vendor so they can see how patients get from the appointment email to the waiting room. The person who owns the test can then run it again from the appointment email.

You may have no contract with the patient's pharmacy or lab. Ask for sample emails and files if they can't give you a test account. Testers can tell you whether they can read the lab's email and sample report. You'll still need the lab's help to check whether a patient can get from that email to the report.

Keep one shared list of problems, including the ones that need a vendor's help to fix. Use the same list to record any steps you couldn't test and who can help you check them.

You can mark the sign-in problem as fixed once you've checked that a patient can follow the link in the email, sign in, and join the right visit. The results problem stays open until a patient can find and read her results.