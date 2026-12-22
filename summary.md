Summarize

  Speaker 1 00:00
I got installed and architected. Okay, the redeploy button and the Str orchestrator only redeploys the apps underneath the app orchestrator.

  Speaker 2 00:14
Correct, correct,

  Speaker 1 00:14
And also that redeploy button is designed like this. For example, let's say this databricks had a new version. Currently, you are on latest, right? Let's say there was a 0.2.4. So it that redeploy button will try to deploy 0.20.4. If you have not like mirrored it in your registry, it will.

00:39
It will basically fail to redeploy, so it's like, redeploy latest version latest is kind of hidden in the UI. Yeah.

  Speaker 3 00:49
Now, latest latest where, right? Latest it in Docker on your Docker or latest in my mirrored repo? Yeah, oscillators. As in, uh, in our?

  Speaker 1 01:09
Yeah, so let's say I released this databricks new version in Atlanta HQ, uh, Docker 0.18.4, and then you click on the redeploy button. It will try to. Start the new container with that image, but it will. Obviously, it won't. It will try to pull it from your registry file, and your registry will not have it correct.

01:39
So it will fail at that point. The?

01:46
Existing container will go down or on that. I'll have to check. Black. Most probably it should not go down. If the next version is like failing for some reason for, let's say the image is not in your register, you can you think?

02:05
Uh, yeah, that's the expectation. Okay, yeah. All right. And, uh, oh, go ahead. So, yeah, that's the expectation for caps. Um, life cycle to update, or that for orchestrator itself. Uh, you have procured 1.2.1, right? I did, yes. For your chaos. So? This morning, we. It is more about 1 hour ago.

02:45
About 1 hour? Yes.

  Speaker 3 02:48
Okay, so the expectation there is once you procure?

  Speaker 1 02:53
Uh, you don't have to do anything. We have a 1 hour loop. Okay, and that one hour Loop basically. Um, some maps of workflow on your SDR worker. To just check if you have procured 1.2.1 or not. If yes, it will deploy that.

  Speaker 3 03:17
Is it 1.2.8? Check for 1.2.1 or it will check for a version higher than the current running version.

  Speaker 1 03:25
So, so it will. Yeah, that's the problem here. I guess what's? What, what's happening now is you have procured 1.2.1 to, but our Loop that I am talking about. It always checks for the latest version available, so I just placed 1.2.2. Some minutes I will write. Yeah, so now

  Speaker 3 03:43
It's

  Speaker 1 03:44
Looking for 1.2.2 in your resistor. And skipping, skipping the 1.2.1. Yeah, I see, so that's what's probably happening. I'll just cross check once also. So what, what I, what we can do here is, I can pin it for your talent. I can pin it back to 1.2.1 and then wait for a one hour Loop.

04:12
Then, it should automatically deploy 1.2.1. Not sure, I don't have to do a

  Speaker 3 04:19
Deployment

  Speaker 1 04:20
Read.

  Speaker 3 04:21
Yeah, I don't have to reply from my pipeline. Do I?

  Speaker 1 04:26
No, no, that's the expectation. But if something fails in the update workflow, I'll let you know. And then. Then basically again it. Then I'll let you know. Basically, you'll have to just manually. Uh, change the docker compose file.

  Speaker 3 04:47
Ah, that's what I was going to say. Do I need to change the docker compose file and then do a redeployment? So, every time we learn, then that is not good, right? Yeah. So, ideally, you should not do you do that.

  Speaker 1 05:06
Uh, the ideal scenario will be like this. You procure the image. And automatically. The orchestrator will take care of the next steps in the 1 hour loop in the 1 hour loop. Yeah, so from from the time you procure in your registry. It should take about one hour, but now the problem here is little special, so I so you have procured 1.2.1, but we have already.

05:35
Bond. One more version now.

05:49
You probably have to give an option to stay on your procured version, not, not always look at our catalog latest version.

  Speaker 3 06:00
I think you should do three things you should check on the three things right, your current, the current version that is running. Versus the. Is there any further version available in the mirrored repo? Versus what is the docker your doctor has, like? There are three separate numbers now, right?

06:23
So whichever is reachable? Should. Deployed, I would say.

  Speaker 1 06:30
Yeah, so the second part that you said, like your registry, we are not scanning today. So we are only looking at two versions. The current deployed version, even the latest version. If your registry has the latest version well, input Workforce should automatically update and stuff. If it doesn't have, then it's just basically failing in silent.

06:56
Okay, so question here, when you say

  Speaker 3 06:59
There is a one hour Loop that checks for the latest version and tries to redeploy itself, right? Yeah, where is that look running? Is it in the jpmc? Vsi.

  Speaker 1 07:13
And that's why we cannot read your jfrog registry so we can only read our. Registry. Yeah, so we so what the logic is that? Basically, so your worker reports us. It reports that I am running 1.1.9. So, we have this information too. So, what that Manor Loop does, all it does is, it reads your current version, and it sees if Atlant has a newer version envelope.

07:46
If it has, then we submit our workflow to your work. They attempt to install this 1.2.2. If customer has it in their registry, if they don't then. It basically just freezes the

  Speaker 3 08:03
At that time. Would you not be able to take a attempt to reinstall this version if the customer has it in the in their registry or attempt to reinstall and whatever newer version is there in the registry.

  Speaker 1 08:21
True, true, so that we? Yeah, we will have to look at that. That, but that is. Yeah, that is, that will be some code change. Um.

08:37
Yeah. Okay, Point taken, so I'll I'll discuss this with the internals. But yeah, I got the point. Okay, for now, uh, I'll I'll just pin it back to 1.2.1, yes. And, and we'll see, like, if if it so ideally in ideal scenarios, I pin it to 1.2.1, and then about one hour, it should automatically deploy it.

  Speaker 3 09:04
And what is this one 22 days behind him? If this was published only one day, every day, that's how this is like 22 days behind from. Yeah, from this. Okay. Yeah, from.

  Speaker 1 09:18
Okay, so I was saying like, ideally, I'll just pin it. And in one in about one hour, you should see the deployed version change to 1.2.1. Nice. If it doesn't happen, I'll probably write your email or something for root cost. And can I include you in this email chain that we have?

  Speaker 3 09:42
What is your email? What have I included here? No, you're not, oh.

  Speaker 1 09:50
Yes, please, another twin.com.

  Speaker 3 09:53
Okay, I will include, you guys.

  Speaker 1 09:57
So, we'll do that if the self update workflow fails for any reason. I'll let you know and then. If that happens, I'll also include manual steps, so manual step is just basically. You change the image manually in the docker Compass.

  Speaker 3 10:13
Yeah, and the docker compose and send it as a deployment. That's what my co-pilot was also saying. Yeah, I would need to update the bump of the version in our in my environment files. Yeah, and uh.

  Speaker 1 10:27
Yeah, yeah, that's a manual way. Will will not, will try not to do that. Yeah. Uh, but I'll I'll let you. It should hopefully work like it should be automatic, but I will let you know, okay.

  Speaker 3 10:44
Okay, sir, that's good. This was the questions that I didn't answer and are going forward. I'll include you also on the signal. Althoughs are probably out of office, but you and I are here, and I need. I am working through the rest of the year. Uh, and we will be regression test in this anyway, so please be available for on your email.

11:06
Yeah, yep. Yep, yep. Yep, I'm also available. Avinash will also be back by next week. Sure, it should be good.

  Speaker 1 11:16
Any other open like, so this is about setup, and so any, any problem you are facing in workflow execution? No, I don't think so, uh, I just want to measure. There are times.

  Speaker 3 11:30
You thought it is nothing for? Ah, that's the only thing that I can think of. Yeah, I want to have some Benchmark it a little bit, right? Okay, how fast is it running nowadays so that in the future, if it goes slow, we can check on the median times and so forth.

  Speaker 1 11:45
And, um, yeah, and then I

  Speaker 3 11:48
Had these three questions that I was writing in this email. So, is it? Yeah, this is what you're going to answer. Uh, the mark of this is requesting.

  Speaker 1 12:14
Ah, okay.

12:19
Okay, so, but okay, my question. My counter questionnaire is what's going wrong here. Like, let's say, okay, Marketplace requesting a newer version.

12:35
Parts going down due to that area. Containers basically erroring out of the not, not anymore. There was a point at one point, but not any of this.

  Speaker 3 12:44
Actually, it should not be a question anymore, right? So, yeah, there might be new versions. Facebook. If I have not procured it keeps.

  Speaker 1 12:54
Yeah, requesting that's, uh, that's the intended Behavior also, and also, we. So, this is how basically we will keep on releasing. Let's say data breaks. We release version 21. But the idea is you, you move it on your own pace, so? Let's say you. One month later, you mirror it, and then it should update.

13:19
Until then, Marketplace will keep on requesting and you will see maybe some failure loss. Like, we tried to install, but no email or something like that, but that that should be harmless if it's if it's like your entire container is going down. Because of this, then let me know.

13:37
Yeah, that's a separate problem. Sure. I, I think I understand that. So, uh, that is not this question anymore.

13:56
Actually start back.

14:03
So, I think what you mean is, like, will the current running container will go down if the pool sails yeah? Hey, um, ideally, it should not go down, and I am pretty sure we have checks that it doesn't kill the container before

  Speaker 3 14:22
We

  Speaker 1 14:23
Pull the new image. Uh, but let's let this question be here. I'll just cross conformance and reply on this inbox. Uh, yeah, I mean,

  Speaker 3 14:35
This is not necessarily. Yeah, the reason, I mean, obviously, you're updating something, but the question is, okay, I mean, you took in. I need to further enhance this question to say case 1.2.2 has come along. And yeah, so, yeah, I mean, as I said.

  Speaker 1 14:53
Um, the versions will. New versions will keep on happening. It's like up to you when you want to move, right? Um. So, but we'll explicitly tell you also, if let's say, there is some critical vulnerability or something we identify. Um, then you may get Communications from us then. Then, you need to update, but otherwise, you can move it on your own place.

15:17
Sure, all right, let's go.

15:24
Thank you. Okay,

  Speaker 3 15:26
Look out for this email. I'm gonna make some more changes to this email based on our discussion right time and

  Speaker 1 15:33
Send it. Write it. Okay, yeah, no ways. Take care, bye. Okay, thank you. Bye, guys. Okay, bye.

=========================
