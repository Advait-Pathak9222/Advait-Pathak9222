![Advait Pathak · IIT BHU Varanasi · Pixel skyline above the ghats](pixel-ghats.svg)

I build machine learning tools and study how stocks behave. Two recent projects took me from the cost of double-checking an AI answer to a market pattern that challenged my first guess.

## ControlPlane

**When is an AI answer worth checking twice?** ControlPlane weighs the potential harm of a wrong answer against the cost of another check. Mandatory safety checks always run.

In the support chatbot demo, try a routine lookup, then the data-leak scenario. The console shows which checks ran, what they cost, and how the system reached its decision.

[**Open the demo walkthrough →**](https://github.com/Advait-Pathak9222/BurningShadows#demo) · [Source code](https://github.com/Advait-Pathak9222/BurningShadows)

## Trexquant Alpha Challenge

I tested daily long–short strategies across the US Top 1000 stock universe and cleared the presentation round.

> **A finding that changed my mind**  
> I expected more profitable companies to rebound more strongly after an overnight drop. In my test, they rebounded less. That changed how I explained the signal.

## Recent projects

| Project | What it does |
| --- | --- |
| [NyayaMitra · Kuku FM](https://github.com/Advait-Pathak9222/KUKU-FM_IIT-BHU-_Advait_Pathak) | Turns a Hindi or Hinglish account of a civil dispute into a draft legal notice, asking follow-up questions when facts are missing. |
| [Prescription Sahayak · Sarvam AI](https://github.com/Advait-Pathak9222/Sarvam_Prescription_agent) | Reads a photographed prescription aloud in one of 11 Indian languages and flags unclear details for a pharmacist to confirm. |

## Open source · ListenBrainz

My merged contributions to MetaBrainz's ListenBrainz include fixing [manual listen entry at noon and midnight](https://github.com/metabrainz/listenbrainz-server/pull/4103), improving validation for [additional listen information](https://github.com/metabrainz/listenbrainz-server/pull/4101) and [listen metadata](https://github.com/metabrainz/listenbrainz-server/pull/4107), and adding [web and API route registration tests](https://github.com/metabrainz/listenbrainz-server/pull/4102).

For the [playlist recording search issue](https://tickets.metabrainz.org/browse/LB-1344), I tested adding live and studio versions of the same track on two local builds. Automated browser tests checked the saved MusicBrainz recording IDs and playlist order after reload.

Two other changes include before-and-after screenshots and local test steps for [Fresh Releases links when album metadata is missing](https://github.com/metabrainz/listenbrainz-server/pull/4143#testing) and [short tracks missing from BrainzPlayer history](https://github.com/metabrainz/listenbrainz-server/pull/4156#testing).
