# Challenges 

## [SLAM](https://en.wikipedia.org/wiki/Simultaneous_localization_and_mapping) 
We humans take for granted that we know where we are. This is extremely hard for robots. Sure, if there's GPS it's easy - you just get your position on earth... But wait a minute, there's literally satellites orbiting the earth, triangulating your position. Imagine the infrastructure needed to do that. And it doesn't even work if you're indoors, in a cave or under the water. What do you do then? 

Thankfully there's something called SLAM (Simultaneous Localization and Mapping) that allows robots to create a map of their environment and localize themselves in it. But it's not that easy and multiple universities and companies are working on different solutions. 

Here's a general [video](https://www.youtube.com/watch?v=-XU54IsG8Vo) about SLAM and here's the [first video](https://youtu.be/U6vr3iNrwRA?si=pCrdfEOIun_fbh1F) of a SLAM course on YouTube.

I can go on for hours about SLAM, I even did my [master's thesis](https://kth.diva-portal.org/smash/record.jsf?pid=diva2%3A1888250&dswid=-7420) on it. But I'll just leave it at that for now and feel free to ask me questions if you're interested in digging deeper.

## Uncertainties in measurements 
Every type of measurement has uncertainties. This includes measuring distances with a ruler or a laser. It's just that the more money you spend on your measurement tools, the smaller the uncertainties are. But no matter what, they're still there. The only place they don't exist is in simulation. Which is why I never test my robots in simulation. The real world is the best simulator. "If it works - it works".

The reason why sensors in the aerospace sector are so expensive is that they need to be very accurate. And the more accurate they are, the more expensive they are. 

No matter what, uncertainties are a fact of life. And when you code your algorithms, you need to take them into account. How you do that is very well described in the course [Applied Estimation](https://www.kth.se/student/kurser/kurs/EL2320?l=en) held by [John Folkesson](https://www.kth.se/profile/johnf) at KTH. 

Here's a fun thought experiment: Let's say that your robot locates an apple at position x1,y1,z1 with uncertainties of 1 cm in x, 1 cm in y and 1 cm in z. If you now simply ask your robot to pick up the apple, it will most likely fail. Why? Because the gripper will probably be around 1 cm off in x, y and/or z. How do you solve this? You take multiple measurements as you move towards the apple and you use Gaussian distributions to get the best estimate of the apple's position. 

## Robustness 
So far I've spoken a lot about different algorithms and many universities like to obsess about these, which makes total sense - they're doing research. But the real world needs more than that. What I've usually found to be the biggest differentiator between a demo robot and a production robot is robustness. I mean that the camera doesn't freeze when it's -30°C, that the compass has proper readings when it's close to an electrical cabinet and that the obstacle avoidance doesn't fail when the readings are noisy. 