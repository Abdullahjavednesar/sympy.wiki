## **Personal Details**

**Name:** Chetna Gupta <br>
**Email:** cheta.gup@gmail.com <br>
**IRC:** chetna on freenode <br>
**Skype:** chetna.gupta3<br>
**Github:** cheatiiit<br>

***
## **Background**
I am a fourth year Computer Science student at International Institute of Information and Technology, Hyderabad, India. I love to take challenges in various fields. I have worked as Google Summer of Code Intern (2013) for Sympy (Python based Computer Algebra System)[1] and have also worked with YouTube Live team as Google Software Engineering Intern (2014) at , Cambridge, USA. During my google internship I came to know about GHC and Anita Borg Insitute. Though I couldn't be a part of the conference this summer because of prior commitments, I became really interested in the kind of work taken up at Systers, specically because of the impact it creates. 

***
## **Skill Set**
I've done coding in several high-level languages (C, C++, C#, Python, Java); What I like most about Python is the simplicity and readability of the language which allow for what I find to be very elegant programs. I have worked on python based web development softwares like Web2py (MVC Model). I have also started getting acquiated with Django and Ruby on Rails. I have also built a website with database support for immigration company in php as part of course project.  

I have been using git, because of my involvement in the sympy project. I'm still learning the little tricks for the version control. 

***
## **Solution**
Looking through [2], I would start with the approach proposed on the lines of Ushahidi Project where PCV onsite will be able to gather data via GPS device or laptop and record information on each location they determine a deaf occupant. This information would be displayed on a web page for PCVs to see and to facilitate the needs of the deaf occupants. Their action would be reported back to Peace Corps.

This solution would then be extended to make the process more user-friendly in the following ways:
1) Pushing preodic map-notifications when an previously attended occupuant might be in need of service again. 
2) Letting an onsite PCV know about an already registered deaf occupant based on shortest path calculated using GPS cordinates.
3) Demarketing occupants served in different colored map notifications (with records) so as to let Peace Corps know about occupants facilitated on the maps itself.

***
## **Details**
1) _**Login Page:**_ Where Peace Corps and Peace Corps Volunteers can sign in/sign up. PCVs current location would be mapped to their GPS coordinates automatically as the login.<br><br>
2) _**Profile Pages:**_ Seperate profile pages for Peace Corps and the PCVs.<br>   **PCV:** PCVs would be able to see their personal information and the occupants they have served.<br> 
**Peace Corps:** Peace Corps would be able to see their personal information and PVCs under them.<br><br>
3) _**Action Page:**_ PCV can record the details of the deaf occupant and the kind of service to be provided which would be stored in the database.<br><br>
4) _**Global Page:**_ Shows various locations with map-pins, indicating deaf occupants, which can be clicked to checkout the progress of the service provided.<br><br>
5) _**Progress Pages:**_ Seperate progress pages for PCV and Peace Corps.<br>
**PCV**: Status of service facilitated to the occupant registered by the volunteer. Also he/she would be able to see the already registered occupants who might be in need of service again.<br>
**Peace Corps**: Occupants to be served by the volunteers under him/her and the occupants already served by his/her volunteers.<br><br>
6) _**Add/Remove PCVs**_: Page for Peace Corps to add or remove PCVs under them.<br>

***
##**Timeline**
To be decided. Would add after first-round of discussion. :)

***
##**FrameWork**
I have started looking through Kohana PhP but there is not much support for the framework in terms of tutorials, documentation etc available online which might limit the scope of the project. It would be great if we can move towards frameworks like Django or Ruby on Rails. Apart from this Web APIs such as ArcGis which is Javascript API would make the interface more client side dependent hence reducing the reliance on web connections in remote areas. 

***
##**Bibliography**
[1] Sympy GSoC Proposal 2013: https://github.com/sympy/sympy/wiki/GSoC-2013-Application-Chetna-Gupta:-Risch-algorithm-for-symbolic-integration <br>
[2] Ushahidi Project: http://youtu.be/MrRfkQuvoyA?list=PLEHn86nuOrtuSQcSrc57-P5IzCnlD4TcT