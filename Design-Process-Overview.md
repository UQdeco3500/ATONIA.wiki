# Conference poster & Promotional Material #
**Conference poster**: [https://github.com/UQdeco3500/ATONIA/blob/c913a6ba9f4c55d5f18dcd14559744d5a5dc3503/promotional material/poster.pdf](https://github.com/UQdeco3500/ATONIA/blob/c913a6ba9f4c55d5f18dcd14559744d5a5dc3503/promotional%20material/poster.pdf)

**Brochure**: [https://github.com/UQdeco3500/ATONIA/blob/7822f7a82e88c3cb2405d640158648e4c33c3e74/promotional material/Brochure.pdf](https://github.com/UQdeco3500/ATONIA/blob/7822f7a82e88c3cb2405d640158648e4c33c3e74/promotional%20material/Brochure.pdf)

**Instruction Video**: 
[[Smart Light Strip]](https://youtu.be/3Oi0JVJNOnM "Smart Light Strip")

----
# Summary #

According to the research[1] , almost three-quarters of university students agree that having a good sleep is more important than their academic success and that good sleep quality the previous night shows more productivity and concentration the next day. 

Based on the research result, we have conducted several user research sessions with university students who is experiencing the sleep issue/insomnia during their bedtime in The University of Queensland (UQ). The result of user research revealed that sleeping issue is common among the university students. Many factors impacted their sleep quality, including stress and anxiety, poor time management, too much screen time and poor sleeping environment. 

Among those factors, the factor “stress and anxiety” was repeatedly mentioned by the participants during our user research process. Users explained that if there is something that could potentially cause them long-term anxiety, such as exams, assignments, or presentations, it can make it difficult to fall asleep at night and leave them feeling fatigued the next day. 

As "suffering from stress and anxiety during users’ bedtime" is one of the most common and impactful issues that significantly affect users' sleep quality and causes them considerable distress, we have decided to focus on this problem space and come up with ways to address it. We would like to help our users improve their overall well-being and mental health through address this problem. We decided to design and develop an application (prototype) to dealt with this problem for our target users.

----
# Process #

In the initial stages, our approach to addressing this problem was to design an application that could be used on a smartwatch. Users could plan their bedtime and use its built-in features like vibrations and white noise playback to help them fall asleep faster. Beside, the application could send reminders to the user's friends to encourage them to go to sleep or receive bedtime-related reminders from their friends (please refer to figures 1-6 for more details). During this design stage, the social concepts we embraced were "awareness" and "activity traces," while the mobile concepts we focused on were "private" and "context-aware“.

Recording sleep feature

<img src="https://github.com/UQdeco3500/ATONIA/blob/master/images_wiki/Prototype_Olive/User_1.png" width=20% height =20%>
<img src="https://github.com/UQdeco3500/ATONIA/blob/master/images_wiki/Prototype_Olive/User_2.png" width=20% height =20%>

> Figure 1: The main page of the user's initial sleep record (Turn Off) 
<br/> Figure 2: The main page of the user's initial sleep record (Turn On) 

Time-setting Feature

<img src="https://github.com/UQdeco3500/ATONIA/blob/master/images_wiki/Prototype_Eva/TS2.png" width=50% height =50%>

> Figure 3. Time setting pages

Music and vibration feature

<img src="https://github.com/UQdeco3500/ATONIA/blob/master/images_wiki/Prototype_Olive/Main_1.png" width=20% height =20%>
<img src="https://github.com/UQdeco3500/ATONIA/blob/master/images_wiki/Prototype_Olive/Main_2.png" width=20% height =20%>

> Figure 4: The main page of the user's active the music function (Turn Off) 
<br/> Figure 5: The main page of the user's active the music function (Turn On) 

Friends-reminding feature (the social feature)

<img src="https://github.com/UQdeco3500/ATONIA/blob/master/images_wiki/Prototype_Eva/Friends2.png" width=40% height =40%>

> Figure 6. How user send reminding message to their friends

However, during the stand-up one session (Week 9), we received several essential feedbacks towards our design form Lorna, which are (1) the interface on the smartwatch is too small, which might limit the usability of our design; (2) we need to help our users to create a sleep-friendly environment, rather than force them to fall asleep at a specific time.

According to these suggestions, we changed our design from a wearable device to a smartphone application and added sensing equipment to contribute to the user's bedroom environment (e.g., we will build a smartlight which emits light of different colours with the music player. Users’ could use their smartphone to control this equipment). We planned to user Arduino board to control the light colour adjustment.

From Week 9 to Week 11, we iterated our design by connecting it to a smart light and identified four main features. They are mode adjustment, light adjustment, audio library, and social feature (for specific details, please refer to images rest rest). Users can use our designed application to control and change the colors of the lights in their room to create a sleep environment that suits their preferences and comfort. They can also play white noise from the audio library to help them relax effectively when they need to fall asleep. Furthermore, they can establish closer connections with their friends by adding reminders for them to go to sleep within the application.

During this stage, we implemented social concepts of awareness, conversation, and friend connections in our design. Many users in our user research mentioned feeling helpless and lonely when they couldn't sleep at night due to anxiety. We aimed to help users establish conversations with other users through the social feature of this application, where they can send each other reminders. This, in turn, helps users realize that they are not alone and that many of their friends care about them, fostering connections between people. The mobile concepts we followed were context-specific and location-specific. The use-case context for this application is when the user is lying in bed, trying to fall asleep, and the location is the bedroom. (please refer to figures 7-18 for more details)

Mode adjustment

<img width="250" alt="home-1" src="https://github.com/UQdeco3500/ATONIA/assets/92308469/07428712-d95b-41fe-b7e5-39173953eae4">
<img width="250" alt="home-2" src="https://github.com/UQdeco3500/ATONIA/blob/master/Prototype2/home-2.png">

> Figure 7: The main page of mode adjustment feature
<br/> Figure 8: The main page of mode adjustment feature

Light adjustment 

<img width="250" alt="light-3" src="https://github.com/UQdeco3500/ATONIA/blob/master/Prototype2/light-3.png">
<img width="250" alt="light-4" src="https://github.com/UQdeco3500/ATONIA/blob/master/Prototype2/light-4.png">

> Figure 9: The main page of light adjustment feature
<br/> Figure 10: The main page of light adjustment feature

Audio library (playing white noises and sharing music with other users)

<img width="250" alt="audio-1" src="https://github.com/UQdeco3500/ATONIA/blob/master/Prototype2/music-1.png">

<img width="250" alt="audio-5" src="https://github.com/UQdeco3500/ATONIA/blob/master/Prototype2/music-5.png">
<img width="250" alt="audio-6" src="https://github.com/UQdeco3500/ATONIA/blob/master/Prototype2/music-6.png">
<img width="250" alt="audio-7" src="https://github.com/UQdeco3500/ATONIA/blob/master/Prototype2/music-7.png">

> Figure 11: The main page of audio library
<br/> Figure 12: The process of using sharing music function
<br/> Figure 13: The process of using sharing music function
<br/> Figure 14: The process of using sharing music function

Social feature (Adding friends within the application and sending sleep reminders to friends)

<img width="250" alt="friend-5" src="https://github.com/UQdeco3500/ATONIA/blob/master/Prototype2/friend-5.png">
<img width="250" alt="friend-6" src="https://github.com/UQdeco3500/ATONIA/blob/master/Prototype2/friend-6.png">
<img width="250" alt="friend-1" src="https://github.com/UQdeco3500/ATONIA/blob/master/Prototype2/friend-1.png">
<img width="250" alt="friend-2" src="https://github.com/UQdeco3500/ATONIA/blob/master/Prototype2/friend-2.png">

> Figure 15: The process of adding friends within the application
<br/> Figure 16: The process of adding friends within the application
<br/> Figure 17: The process of sending reminders to users' friends 
<br/> Figure 18: The process of sending reminders to users' friends 

In the end, we conducted a series of user tests and, based on the feedback we received during these tests, updated our prototype design. We added a wider variety of white noise options and made the interface for mode adjustment and light adjustment more user-friendly. After completing user evaluations, we began the implementation phase.

## Prototype (Demo) Link ##

* functional prototype 1 (prior to user evaluations): https://drive.google.com/file/d/1TvKwk2aBdIJLmEdbRZtM4bjQJhbq1nNO/view?usp=sharing
![screenshot](https://drive.google.com/file/d/1a-E512J8IJOmq0SQJAiYN17rlNPd7Jpb/view?usp=drive_link)
* **Here is the link to our demo: https://incredible-blini-0d6ddf.netlify.app**

----

## Innovation ##

Regarding innovative elements, the innovation in this multifunctional sleep-enhancing prototype shines through its unique social features. By facilitating connections with friends, users can not only view their friends' sleep conditions but also send thoughtful reminders to promote healthier sleep habits within their social circle. This emphasis on social connectivity adds a novel dimension to the device, which fosters a supportive sleep community and makes it a standout innovation in the realm of sleep-enhancing technology. There are no similar functions currently available on the market, making this social feature a distinctive and pioneering aspect of the prototype.

----

## Limitation ##

Our current design's most significant limitation is the limited number of user evaluations we have conducted. This restricts our ability to optimize and iterate our user-centred prototype further. Additionally, due to time constraints, we were unable to test our prototype's functionality in a real context (i.e., users' bedrooms) and collect user feedback. Instead, we provided users with scenarios and asked them to imagine based on these text stories. The feedback obtained in this type of testing may differ from what users would experience when using the prototype in their actual bedroom, limiting the practicality of the prototype. Lastly, due to our limited coding skills, we were unable to connect our smart light with the prototype, and during the presentation, we could only simulate how they would operate. If possible, we hope to further refine our prototype in the future and gather more feedback based on real-context usage.

----

# Team Collaboration #

| Type  | Personal Contribution |
| --- | --- |
| **Hsin-Yun Chang** |  - user research, user evaluations, prototype design, front-end coding (social feature and final code combination) and wiki-page uploading|
| **Yanni Chen** | - user research, user evaluations, front-end coding (audio library and sharing function), promotional material generation (the conference poster) and wiki-page uploading|
|**Shaun Joe Elapumkal**|- user research, Figma initial prototype design, functional prototype 1 design and code and wiki-page uploading.
|**Yushan (Eva) Jiang**|- user research, user evaluations, front-end coding and wiki-page uploading|
|**Ruobing (Carrie) Wang**|- user research, user evaluations, main prototype design, promotional material generation (the brochure), and main wiki-page uploading.

----
# Reference #

> [1] S. Rodgers, B. Maloney, B. Ploderer, and M. Brereton, “Managing stress, sleep and technologies: an exploratory study of Australian university students,” in Proceedings of the 28th Australian Conference on Computer-Human Interaction - OzCHI ’16, Launceston, Tasmania, Australia: ACM Press, 2016, pp. 526–530. doi: 10.1145/3010915.3010961. 

> [2] K. Stawarz et al., "Co-designing opportunities for Human-Centred Machine Learning in supporting Type 1 diabetes decision-making," (in English), International Journal of Human-Computer Studies, vol. 173, p. 103003, 2023/05/01/ 2023, doi: 10.1016/j.ijhcs.2023.103003.

> [3] S. Jalil, S. Rafi, Thomas, K. Moran, and W. Lam, "ChatGPT and Software Testing Education: Promises & Perils," arXiv pre-print server, 2023-03-11 2023, doi: None
arxiv:2302.03287.

> [4] A. Joyce. "Inclusive Design." Nielsen Norman Group. "https://www.nngroup.com/articles/inclusive-design/#:~:text=sense%20of%20belonging.-,Inclusive%20design%20describes%20methodologies%20to%20create%20products%20that%20understand%20and,location%2C%20language%2C%20and%20race. (accessed 25th September)"

> [5] (2011). Strengths-Based versus Deficit-Based Approaches. [Online] Available: "https://fromhungertohealth.files.wordpress.com/2016/02/strengthsvsdeficitrb.pdf"










