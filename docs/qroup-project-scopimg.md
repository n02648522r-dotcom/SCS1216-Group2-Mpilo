                          
                       FALCULTY OF APPLIED SCIENCE
                                         DEPARTMENT OF COMPUTER SCIENCE

PROJECT TITLE
MPILO HOSPITAL	GROUP
KEYBOARD(COMPUTER FUNCTIONS AND INTERCONNECTIONS)
SCS1216 Semester Group
	



Gamuchirai Shava	N02645474W
Peter Mhondiwa	N02642757J
Msizi Graduate Dube	N02646736M
Bradley Gondodyai	N02648522R
Leslie Cheure	N02642514Q
Trevor Makumbe	N02641628F
O’Brien Chikuvadze	N02641390F
Steve Bhera	N02644186T
Anotida Carlos Chemhere	N02644698P
Takudzwa Mutakwa	N02643522M
Tadiwanashe Nzveda	N02646258B
Ian Gumbo	N02641924C
Takudzwa Banganwa	N02640662Q
Tadiwa M Magure	N02643907L
Butholethu Braneal Mudavanhu	N02641209Y
	
.PART B ; Research Question, Aim and Objectives

Research Question
How does a shared bus interconnection compare with a point-to-point interconnection in terms of data transmission waiting time and link utilisation when medical devices transmit readings?
Aim
To develop a simulator that can be used to compare shared bus and point-to-point connections structures in order to see how they work  when managing  data transmissions from medical devices.
Objectives
1.	To develop a simulator that shows how medical devices send readings using a shared bus and point-to-point connections.
2.	To run the simulator using both types of connections and record the waiting time and link usage for each one.
3.	To compare the results from the simulator with calculations done manually using a transmission timeline to check if the simulator is producing correct results.

PART C ; OUR TOPIC
Mpilo Hospital – “No Traffic Jams Inside the Box”
Our topic: Computer functions and interconnections. Our project uses Mpilo Hospital as a realistic example to explore how computer components communicate when several devices need to send information through the same system. We will create a small software simulator that compares a shared bus with dedicated point-to-point connections. The aim is to show how the choice of connection can affect waiting time and how busy each link becomes.
How the project covers the required sub-topics
	1. Computer components The simulator will represent components such as a processor, memory and input/output devices. In the hospital example, these can stand for the computer resources and connected devices that handle or exchange information. We are modelling their communication, not claiming to reproduce Mpilo Hospital’s actual computer network.
	2. Computer functions We will explain the basic work a computer performs: receiving input, processing information, storing data and producing output. The simulator will focus on the communication needed for these components to pass information between one another while carrying out those tasks.
	3. Interconnection structure An interconnection structure is the arrangement that allows computer components to communicate. Our project will show how the same set of components can be connected in different ways, and how that arrangement influences the movement of information.
	4. Bus interconnection In the shared-bus model, several components use one common communication path. If more than one component tries to send information at the same time, it may have to wait for its turn. The simulator will record this waiting time and show how heavily the shared bus is used.
	5. Point-to-point interconnection In the point-to-point model, components communicate through separate links rather than competing for one shared path. We will compare the waiting time and link usage with the shared-bus results to see when dedicated connections make communication more efficient.
What the comparison will demonstrate: Using the same set of communication requests in both models will make the comparison fair. We will examine the time devices spend waiting and the usage of each communication link. A short timeline worked out by hand will be used to check that the simulator produces the expected result. This should help us explain, in a practical way, why the way computer parts are connected matters in a busy environment such as a hospital.

PART D ; WHY IT MATTERS 

These days hospitals have been modernized and now depend on digital information systems to support processing , handling as well as the sharing of information.in a hospital it  is important to have  efficient computer operations because delays in processing has a great impact on how quick users get to access the information they need .
There might be competition for shared communication resources and routes as well
Zimbabwe’s Ministry of health and Child Care , identifies timely access to health information as well as the interaction of health institutes as important priorities and this clearly highlights the importance of a reliable information system within the healthcare sector, and this was identified through the eHealth Strategy from 2021-2025
Our project, “no traffic jams inside the box ”, investigates how communication between components differs when using a shared bus compared with a dedicated point-point connection . this is done measuring the waiting time . the simulator will demonstrate how the choice of interconnection structure can influence communication efficiency     

 
SOURCE :CITE, Mpilo Hospital forced to improvise amid chronic equipment shortages https://cite.org.zw/mpilo-hospital-forced-to-improvise-amid-chronic-equipment-shortages/

PART E; DATA PLAN

Mpilo hospital: No traffic jams inside the Box
1. Introduction 
We will use data to show how hospital machines send information to the central computer system.

Two connection to use are:
i. Shared bus connection 
ii. Point-to-point connection 

We put the same data on these connections to compare on how fast they transfer it.

2. Data we will use:
3 hospital machines we will use are
1) Heart rate machine
2)Blood pressure machine
3)Temperature machine
Data	Explanation 
Device Name	The name of the machine sending information 
Arrival time	When the information is ready to be sent
Data size 	Amount of the information being sent
Transmission 	Time taken to send information 
Waiting time 	Time spent waiting before sending 
Completion time	Time wrhen sending is finished 
Link usage	How mich time is the connection is being used 
	

3 Source of data 
-Using python will create our sample data and not use real patient information because our project is only a computer simulation.

4. SAMPLE DATA IN THE PROJECT:
Device 	Arrival 	Sending Time
Heart rate machines 	0	2
Blood pressure machine 	0	3
Temperature machine 	1	1

Note : These are not real hospital measurements but made-up values for testing.
 
5. How will we use the data

We will use the data  to test our 2 connection methods which are:
1. Shared bus connection 
All machines use one connection to send information.

If one machine is sending information, the other machines have to wait until the connection is free.

2. Point ot point connection 
Each machine has its own connection

This allows machines to send information at the same time without waiting for each other to use the same link.
6. How will we analyse the data?

We will compare the 2 by checking :
Waiting time:how long each machine waits before sending information 
Transmission Time: how long it takes to send information 
Completion time: when all information has finished sending 
Link usage time: how much time the connections are busy sending information 

7 . How will prove that the results are correct 

We will calculate by hand before using our python program to prove.
For example, with a SHARED BUS

Machine 	Start time	Finish time	Waiting time
Heart rate	0	2	0
Blood pressure 	2	5	2
Temperature 	5	6	4


Total waiting time =6 units
We will enter the same information on the program to see if it produces the same results.

8. Why we need this data
1. To understand the computer machines communicate
2.To find out how long machines wait before sending information 
3. To compare Shared Bus and Point to point connections
4. To find out which method gives better results.
  
PART F : BUILD PLAN AND TEST PLAN 

Software built: Python simulator
Tools used:github codespace, GitHub lovable.GitHub lovable.dev,gemini
Proof: A small hand-worked timeline the simulator produced.


A simulator was built using the mentioned tools above. The simulator reads timestamped vital sign arrivals. It models sensors transmitting fixed-size packets to a CPU using a shared bus versus point-to-point links. Th e proof is a small hand-worked timeline the simulator is calculated to produce.


Bus vs Point-to-Point: Hand Calculation (First 4 Rows)
Manual verification of the simulator output (bus_vs_p2p_sim_v2.py, default settings: first 4 data rows).
1. Given parameters
•	Dataset: DataSet_Measures_Complete.csv, first 4 data rows; User_ID is dropped.
•	Each row produces 3 packets (HR, Systolic_BP, Diastolic_BP), all arriving at the row's timestamp: 4 rows × 3 = 12 packets.
•	Cycle time = 1 ms. Packet = 8 bytes, bus moves 8 bytes per cycle, so cycles per packet = ⌈8 / 8⌉ = 1, and transfer time T = 1 ms.
•	Bus: one shared channel, priority arbitration HR > Systolic_BP > Diastolic_BP. P2P: one dedicated link per sensor (3 links).
•	Time is measured from the first timestamp (14:08:56.925), which is t = 0.
2. Arrival times
Arrival time = row timestamp − first timestamp.
Row	Timestamp	Calculation	Arrival (s)
1	14:08:56.925	reference	0.000
2	14:08:58.931	58.931 − 56.925	2.006
3	14:09:00.929	60.929 − 56.925	4.004
4	14:09:02.930	62.930 − 56.925	6.005

The gaps between rows are about 2 s, far larger than the 3 ms the bus needs to serve one row. The bus is therefore always empty when a new row arrives, and each row can be solved on its own.
3. Shared bus
At each row's arrival time, the 3 packets compete for the bus. Priority decides the order:
•	HR (highest priority) gets the bus immediately: start = arrival, wait = 0.
•	Systolic_BP waits for HR to finish: start = arrival + 1 ms, wait = 1 ms.
•	Diastolic_BP waits for HR and Systolic_BP: start = arrival + 2 ms, wait = 2 ms.
Formulas: start = arrival + wait; completion = start + 1 ms; wait = start − arrival.
Packet	Row	Sensor	Arrival (s)	Start (s)	Completion (s)	Wait
0	1	HR	0.000	0.000	0.001	0 ms
1	1	Systolic_BP	0.000	0.001	0.002	1 ms
2	1	Diastolic_BP	0.000	0.002	0.003	2 ms
3	2	HR	2.006	2.006	2.007	0 ms
4	2	Systolic_BP	2.006	2.007	2.008	1 ms
5	2	Diastolic_BP	2.006	2.008	2.009	2 ms
6	3	HR	4.004	4.004	4.005	0 ms
7	3	Systolic_BP	4.004	4.005	4.006	1 ms
8	3	Diastolic_BP	4.004	4.006	4.007	2 ms
9	4	HR	6.005	6.005	6.006	0 ms
10	4	Systolic_BP	6.005	6.006	6.007	1 ms
11	4	Diastolic_BP	6.005	6.007	6.008	2 ms

4. Point-to-point
Each sensor has its own link, so the 3 packets of a row transmit in parallel. Each link is idle when its packet arrives (the previous packet on that link finished about 2 s earlier), so start = arrival and wait = 0 for all 12 packets.
Packet	Row	Sensor	Arrival (s)	Start (s)	Completion (s)	Wait
0	1	HR	0.000	0.000	0.001	0 ms
1	1	Systolic_BP	0.000	0.000	0.001	0 ms
2	1	Diastolic_BP	0.000	0.000	0.001	0 ms
3	2	HR	2.006	2.006	2.007	0 ms
4	2	Systolic_BP	2.006	2.006	2.007	0 ms
5	2	Diastolic_BP	2.006	2.006	2.007	0 ms
6	3	HR	4.004	4.004	4.005	0 ms
7	3	Systolic_BP	4.004	4.004	4.005	0 ms
8	3	Diastolic_BP	4.004	4.004	4.005	0 ms
9	4	HR	6.005	6.005	6.006	0 ms
10	4	Systolic_BP	6.005	6.005	6.006	0 ms
11	4	Diastolic_BP	6.005	6.005	6.006	0 ms

5. Summary metrics
Average waiting time
•	Bus: (4 × 0 + 4 × 1 + 4 × 2) ms / 12 = 12 ms / 12 = 1 ms
•	P2P: 0 ms / 12 = 0 ms
Maximum waiting time
•	Bus: 2 ms (Diastolic_BP packets). P2P: 0 ms.
Packets that waited
•	Bus: 8 of 12 (4 Systolic_BP + 4 Diastolic_BP). P2P: 0.
Maximum queue length
•	Bus: 3 (all three packets are queued at the instant a row arrives). P2P: 1 per link.
Busy time
•	Bus: 12 packets × 1 ms = 12 ms = 0.012 s. P2P: 12 ms in total, which is 4 ms on each of the 3 links.
Observation span = last completion − first arrival
•	Bus: last packet (Diastolic_BP, row 4) completes at 6.005 + 0.003 = 6.008 s, so span = 6.008 − 0 = 6.008 s.
•	P2P: last packets complete at 6.005 + 0.001 = 6.006 s, so span = 6.006 s.
Utilization = busy time per channel / span
•	Bus: 0.012 / 6.008 = 0.001997 = 0.1997 %
•	P2P (per link): 0.004 / 6.006 = 0.000666 = 0.0666 %. The mean over the 3 links is the same, 0.0666 %.
The 'active' utilization is identical, because no gap between arrivals exceeds the 60 s idle threshold.
6. Final comparison and check against the simulator
Metric	Bus (hand)	P2P (hand)	Simulator matches?
Packets	12	12	Yes
Channels	1	3	Yes
Average wait	1 ms	0 ms	Yes
Maximum wait	2 ms	0 ms	Yes
Packets delayed	8	0	Yes
Max queue length	3	1	Yes
Busy time	0.012 s	0.012 s	Yes
Observation span	6.008 s	6.006 s	Yes
Utilization	0.1997 %	0.0666 %	Yes


https://github.com/n02641924c-cmd/Bus-Vs-point-to-point-

PART G : TEAM PLAN 
Mpilo Hospital
Team Plan
Our group will work together to develop the project titled No Traffic Jams based on Mpilo Hospital.  Each member will have a specific responsibility  to ensure that the project is completed successfully

- Roles and Leader : Coordinates group activities, distributes tasks and ensures that deadlines are met.

- Researcher: Finds public, de-identified hospital sensor or vital-sign datasets and records the sources. 

- Programmer: Develops the simulator to demonstrate how data travels through a shared bus and dedicated point-to-point connections.

-  Tester and Documentation Officer: Tests the simulator, checks the results against hand calculations and prepares project documentation.

Meetings: The group will meet every Tuesday and Friday at 2:00 PM to discuss progress, solve problems and plan the next activities.

Minutes: The secretary will record attendance, topics discussed, decisions made, tasks assigned and deadlines. The minutes will be saved in the group’s GitHub repository for future reference.

All members will participate actively and contribute to the successful completion of the project.

PART H : BIGGEST RISK AND PLAN B


BIGGEST RISK: The simulator may give wrong waiting times or link usage because of errors in its timing or arbitration logic, such as which componet gets the bus when two are ready at once, or because it isnt finished in time. The results would then look convincing but couldn’t be trusted.



HOW WE REDUCE IT:Before coding, we work out a small timeline by hand  and fix the rules (arrival times , transfer time, tie breaking ).we  build the shared bus first check it against that timeline and only then add point topoint links.


PLAN B (lower tech fallback):If the simulator fails we show the same comparison with a spreedsheet or a paper timeline chart.Each row is a link and each column is a time slot.We fill in who is sending and wh0 is waiting then calculate:

 WAITING TIME  = TIME TRANSFER STARTS - TIME READING IS READY 
 LINK USAGE = BUSY TIME / TOTAL TIME * 100


PART I : GitHub Repository









