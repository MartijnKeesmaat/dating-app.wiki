# Target audience, persona
I will use the profile [Kaspersky.com](https://www.kaspersky.com/blog/online-dating-report/) defined and this job posting from [Sysnel](https://nl.linkedin.com/jobs/view/software-engineer-at-sysnel-1142072954) as a basis for my target audience during this project:
- 34 years old
- Male
- Device-savvy and has mobile devices
- Works full-time
- Works as a software engineer at Sysnel
- Socially awkward

<br>

# Job stories
- When I come home from my job as an Engineering Manager as I'm watching a Netflix show om my ChromeCast, I want to find potential relations, so I can Netflix and chill with someone.
- When I am the first login in, I want to create a profile, so I can have the opportunity to show the best side of myself.
- When I am looking for potential relations, I want to be able to filter the results, so I can have an influence on the results I am searching for. For example finding people that live close to me, or people that are close to me in age.
- When I come across a profile of someone I am interested in, I want to have an easy way to approach that person, So I can easily start a conversation.

<br>

# Page overview
Below are the first sketches of the dating site. These were made to get a better view of the pages and features. I should also note that these sketches are the first iteration of the concept and will be adjusted in future revisions. 

<br>

![](https://github.com/MartijnKeesmaat/dating-app/blob/master/hosted-images/app/sketch1.png?raw=true)

<br>

![](https://github.com/MartijnKeesmaat/dating-app/blob/master/hosted-images/app/sketch2.png?raw=true)

<br>

![](https://github.com/MartijnKeesmaat/dating-app/blob/master/hosted-images/app/sketch3.png?raw=true)


<br>

# Design v1
Below you will see some of the first iterations of the site. The goal of these was to get a better idea of what content and functionalities I want on the site. This also helps for setting up the code, which I can now do more easily with this high fidelity design.

<br>

![](https://github.com/MartijnKeesmaat/dating-app/blob/master/hosted-images/app/profile.jpg?raw=true)

<br>

![](https://github.com/MartijnKeesmaat/dating-app/blob/master/hosted-images/app/search.jpg?raw=true)

<br>

# Project
The user-profile I am using is from the research I did at [week 2](https://github.com/MartijnKeesmaat/dating-app/wiki/Week-2#target-audience-persona)

### Problem
People that work in tech: software-engineers, web-developers, game-developers have the stereotype of being socially awkward. 
When people are socially awkward or have social anxiety, a job like a programmer is according to sites like [tradeSchools.net](https://www.trade-schools.net/articles/with-social-anxiety.asp) and [socialAnxietyShortcuts.com](http://socialanxietyshortcuts.com/jobs-for-social-anxiety/) a good option.

[tradeSchools.com](https://www.trade-schools.net/articles/with-social-anxiety.asp) claims:
> A lot of social anxiety sufferers turn to this career sector for good-paying jobs that can often be performed alone, or at least with limited interactions with others. But as they gain professional experience and grow their technological expertise, many of them also end up developing more confidence in their ability to handle a variety of social situations. Their fears of being judged by other people are frequently overcome by the fact that they receive a lot of respect for their skills. Look into roles like:

And [socialAnxietyShortcuts.com](http://socialanxietyshortcuts.com/jobs-for-social-anxiety/) claims:
> Computer programming is an obvious job for people with social anxiety. If you love problem-solving and are attracted by a career involving long periods of independent focus, it could be one of the best choices.

According to [mayoClinic.com](https://www.mayoclinic.org/diseases-conditions/social-anxiety-disorder/symptoms-causes/syc-20353561) Signs and symptoms of social anxiety disorder can include persistent:
- Intense fear of interacting or talking with strangers
- Avoiding doing things or speaking to people out of fear of embarrassment
- Avoiding situations where you might be the center of attention
- Fear of situations in which you may be judged
- Worrying about embarrassing or humiliating yourself

### Conclusion
People that work in tech are more likely to have a form of social anxiety. This is because, if you work as a programmer, you have minimal social interactions in comparison to other jobs like a UX designer would. As mentioned above social anxiety makes it harder to talk with strangers. This insight set the basis for my **job story**:

**When I** have trouble connecting with people that I don't know, **I want** to be able to get to know someone I am interested in, in an effortless and painless manner, **So I** can start that first awkward conversation more easily.

### Solution
> A dating app feature for getting to know people more easily.

When you see someone you want to connect with, you can send an ice-breaker. This is a series of image-pairs. You select the image, you like the most. When you completed the series, it will be sent to the other person. So, for example, you see two images, one of someone staying inside, watching a movie and an image of someone at a party. You click on the movie image and if the other does as well, you will see the result. Now you have an easier way of starting the conversation because you both prefer to stay inside and watch a movie.
 
### Design
![](https://github.com/MartijnKeesmaat/dating-app/blob/master/hosted-images/app/ice.jpg?raw=true)

#### Requirement list
- **M**: A modal that responds to a click, it should close on an inner-button and/or click on the overlay
- **M**: There should be a set of two options that can be selected by the user
- **S**: There are multiple sets of options
- **M**: If all options are selected the form will be submitted
- **S**: This form can be sent to another user
- **C**: The user can create an account to submit this/her details
- **C**: The user can attach a message to his/her submission

# Back-end
## Summary
- Setup an express server with PUG as the templating engine.
- Created routes
- Added static HTML to the app
- Looked at how to add [dynamic data in PUG](https://github.com/MartijnKeesmaat/dating-app/commit/04a564223412468bd0a4d9d47d77eaba938646b2)

#### Notes
This week I also spent more time studying each subject: 
- [Notes on PUG](https://www.notion.so/martijnkeesmaat/Pug-3f3f493af0bc47118196e3e83165d5ce)
- [Notes on Express](https://www.notion.so/martijnkeesmaat/Express-cf1611e789424249af110849758d10a1)
- [Notes of the transfer assignment](https://www.notion.so/martijnkeesmaat/Transfer-assignment-dc04144272124d83905e91d9372a6f52)
- [Notes of Node.js + assignments](https://www.notion.so/martijnkeesmaat/Node-js-544ca0c42ec54eb0a4ea986149160e93)
- [Notes on middleware](https://www.notion.so/martijnkeesmaat/Middleware-c9b3f5ff2bf34d789acde953af581b74)
- [Notes on MVC](https://www.notion.so/martijnkeesmaat/MVC-1faeb4898f514c69967760ce00f0e11f)


## Resources used
Most resources I used are linked in the notes above. Probably missed the occasional stack overflow search.

## Any thoughts?
It was really useful diving more into these topics. As mentioned above I spent the extra time I had on researching the technologies and extra topics, which helped in making the assignment and experiment with more advanced topics. Like rendering data from the ```index.js```, [mixins](https://pugjs.org/language/mixins.html), [includes](https://pugjs.org/language/includes.html) and [inheritance blocks](https://pugjs.org/language/inheritance.html) from PUG, MVC, middleware and HTTP.