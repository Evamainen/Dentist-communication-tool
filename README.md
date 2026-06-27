# Dentist-communication-tool
Final project for the Building AI course

## Summary

A tool that lets dentists turn their examination findings into clear, plain-language summaries for patients — covering treatment options, the risks of leaving conditions untreated, the expected prognosis, and a cost estimate both for now and as those costs accumulate over time.


## Background

In my daily work, I constantly hear patients say that my appointment is the first time in their lives they’ve heard a clear message about what’s been found, where it could lead, how it’s treated, and what the whole thing will cost. It makes me wonder why patients don’t feel they’re getting clear information from professionals.
One reason is time. There simply isn’t time to have a long conversation and look up cost estimates for each individual finding separately in the patient records system. A second reason is our professional language — it makes us forget that patients don’t understand what the terms actually mean, even when they do hear the findings. A third reason is the limits of human memory. A clinician can’t recall off the top of their head the, say, 5-year survival rate of a ceramic filling versus a composite one, while simultaneously remembering similar supporting figures for every other treatment recommendation — even though this is exactly the kind of factual comparison patients so often want when weighing their options.
At least in Finland, communication isn’t our strong suit, and you constantly hear complaints about doctors’ lack of communication skills in particular. The goal would be to free up the clinician to focus even better on the patient encounter during the appointment, and to remove the need to turn to the computer to look up every answer and find support for the conversation.

## How is it used?

Ideally, the patient records system would be able to generate a summary from my speech already during the examination, or at the latest from the notes entered into the system. At this stage, however, the tool is still just for my own use and separate from the patient records system. So in this version, the key thing is that findings and the desired treatment options can be clicked through very quickly. For now, the findings are also limited to the most common ones and their treatment recommendations, such as caries and periodontitis.

## Data sources and AI methods

The underlying data must be reliable, research-based information. At its best, the underlying data could update itself with the latest large-scale studies, or suggest an update (this would also require a companion tool that generates summaries of the newest research for the dentist). For now, though, it’s enough to start with the information in the rationale section being predefined — reliable and concisely formulated, based for example on the Finnish Käypä Hoito (Current Care) guidelines.

## Challenges

The biggest challenge is the restrictions on using patient data, especially in tools outside the patient records system. More specific patient parameters, such as age and sex, can’t be used, even though in reality they do affect the treatment recommendation and prognosis. So this part is left to the dentist’s own judgment.
A second problem is usability. Using the tool should be so easy and effortless that it wouldn’t take any time away from the appointment — on the contrary, it would free up time for conversation and send the patient home with a summary of everything that was discussed.

## What next?

The next step would be to make the tool even more usable and to integrate it into the patient records system. In the future, continuous updates to both the scientific data and the costs would become valuable add-ons.
