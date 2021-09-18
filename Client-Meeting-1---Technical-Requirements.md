# Technical requirements suggested by the client 
# Understanding priorities and formulating measurable requirements



**System performance :**
1. Doctor appointment registration must be fast
2. Application must support 5000 concurrent users without compromising on speed
3. The pages on the website should be loaded in 90% of the cases in less than 2 seconds, and in 99% of the cases, in less than 5 seconds. 

_Reformulation required_
1. Doctor appointment registration must be fast : 
This requirement is not measurable and needs to define a specific part of the reservation service and how fast it should be.

**Video Performance**
1. The system must support a total of 100 simultaneous video calls between a patient and a doctor
2. Video quality needs to be good enough to have users feeling comfortable.

_Reformulation required_

2. Doctor appointment registration must be fast : 
It’s a good target to aim for users feeling good, but measuring feelings is difficult. Some testable measurements should be agreed on with the client.

**Security**
1. All users of the system must identify themselves with multi-factor authentication.
2. All views of medical records of patients must be written to an audit log and stored for 5 years
3. The system needs to be secure in all possible ways.

_Reformulation required_

3. The system needs to be secure in all possible ways.
This requirement is not clear and is more like a heading to a list of all security requirements than one clearly defined requirement.

**Availability**
1. The application must always be available to any user
2. The website must be compatible with all major browsers, i.e. the latest versions of Firefox, Chrome and Edge (Chromium)

_Reformulation required_

1. The application must always be available to any user
It is very expensive and often impossible to ensure 100% availability. 
This is not even necessary for this system, as it is not used in emergency situations. This requirement is not realistic.