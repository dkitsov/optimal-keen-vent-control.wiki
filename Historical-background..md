I was an early adopter of the Keen vent system, aiming to enhance temperature balance in my home and direct airflow to occupied rooms. My experience, however, wasn't as seamless as I'd hoped. The software appeared incomplete, and the system's reliance on cloud services caused problems during outages.

Unexpectedly, the vents would sometimes open and close on their own without the system running. I faced a particular issue with vent positioning accuracy. When set to open at 100, some larger vents would swing to that position but then recoil back to a position between 60 to 70, likely due to their weight and design limitations. Unfortunately, there was no software solution to address this problem.

[Video link.](https://www.dropbox.com/s/53ptnkj5t1gkcpi/IMG_3843.MOV?dl=0)

Upon contacting customer service, they advised purchasing new vents, as they do not repair mechanical issues. They suggested that the vents might have been improperly installed, but did not take responsibility for any potential design flaws. I tried devising my own solutions, such as using magnetic tapes to help the louvers adhere to the frame, and increasing friction between the control arm and chassis. Sadly, these attempts proved unsuccessful.

Disappointed and having invested a significant amount of money, I nearly abandoned the system. However, a search for "third-party control for keen vents" led me to Home Assistant and the work of [Daniel M. Zimmerman](https://github.com/dmzimmerman), specifically, his [HomeAssistantKeenVentsEcobeeAutomation](https://github.com/dmzimmerman/HomeAssistantKeenVentsEcobeeAutomation) project.

Over the two years, I was able to adapt, change and build upon it to make the system work well for me, including the small but non-obvious modifications that prevented the backlash.
Significant progress and departure from the original occurred in early 2023 when I had the time to think about different approaches to setting the vent position, no longer relying on the threshold setting.


The rest is history.