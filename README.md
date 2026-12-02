# EXPERIMENT 6: SERIES QUEUES WITH INFINITE CAPACITY – OPEN JACKSON NETWORK

**Date:** 02/12/2026

## AIM

To find:

1. Average number of materials in the overall system.
2. Average number of materials in each conveyor.
3. Average waiting time of each material in the system.
4. Average waiting time of each material in each conveyor.

The arrival of materials follows a Poisson process with a mean inter-arrival time of 12 seconds. The service times of three lathe machines arranged in series follow exponential distributions with mean service times of 1 second, 1.5 seconds, and 1.2 seconds, respectively. The average service time of the robot is 6 seconds.

## SOFTWARE REQUIRED

- Visual Components
- Python

## THEORY

An **Open Jackson Network** is a queuing system consisting of multiple service stations connected in a network. Customers can enter the system from outside, move between service stations, and eventually leave the system.

The main characteristics of an Open Jackson Network are:

1. Each service station has infinite queue capacity.
2. Customers arrive at each station according to a Poisson process.
3. Each service station has one or more servers with exponential service-time distributions.
4. Customers completing service at one station may move to another station.
5. Customers may leave the network after completing service.

In this experiment, three lathe machines are arranged in series. Materials pass through the three stations one after another.

The arrival rate is:

\[
\lambda=\frac{1}{\text{Mean inter-arrival time}}
\]

The effective service rate at each station is:

\[
\mu_i=\frac{1}{\text{Lathe service time}_i+\text{Robot service time}}
\]

For each station, the average number of materials in the system is:

\[
L_{s_i}=\frac{\lambda}{\mu_i-\lambda}
\]

The average number of materials waiting in the queue is:

\[
L_{q_i}=L_{s_i}-\frac{\lambda}{\mu_i}
\]

The average waiting time in the queue is:

\[
W_{q_i}=\frac{L_{q_i}}{\lambda}
\]

The average time spent in the overall network is:

\[
W_s=\frac{L_s}{\lambda}
\]

Where:

- \(\lambda\) = Arrival rate of materials.
- \(\mu_i\) = Service rate of station \(i\).
- \(L_{s_i}\) = Average number of materials at station \(i\), including service.
- \(L_{q_i}\) = Average number of materials waiting in the queue at station \(i\).
- \(L_s\) = Average number of materials in the overall network.
- \(W_{q_i}\) = Average waiting time in the queue at station \(i\).
- \(W_s\) = Average time spent in the overall network.

The system is stable only when:

\[
\lambda<\mu_i
\]

for all three service stations.

## PROCEDURE

1. Enter the mean inter-arrival time of materials from the feeder.
2. Enter the mean service times of the three lathe machines.
3. Enter the additional service time taken by the robot.
4. Calculate the arrival rate and service rate of each station.
5. Check whether the arrival rate is less than the service rate at all three stations.
6. Calculate the average number of materials in each station.
7. Calculate the total average number of materials in the overall system.
8. Calculate the average number of materials waiting in each conveyor.
9. Calculate the average waiting time in each conveyor and the average time spent in the overall network.

## PROGRAM

```python
arr_time = float(input("Enter the mean inter arrival time of objects from Feeder (in secs): "))

ser_time1 = float(input("Enter the mean inter service time of Lathe Machine 1 (in secs): "))
ser_time2 = float(input("Enter the mean inter service time of Lathe Machine 2 (in secs): "))
ser_time3 = float(input("Enter the mean inter service time of Lathe Machine 3 (in secs): "))

Robot_time = float(input("Enter the Additional time taken for the Robot (in secs): "))

lam = 1 / arr_time

mu1 = 1 / (ser_time1 + Robot_time)
mu2 = 1 / (ser_time2 + Robot_time)
mu3 = 1 / (ser_time3 + Robot_time)

print("--------------------------------------------------------------")
print("Series Queues with Infinite Capacity - Open Jackson Network")
print("--------------------------------------------------------------")

if (lam < mu1) and (lam < mu2) and (lam < mu3):

    Ls1 = lam / (mu1 - lam)
    Ls2 = lam / (mu2 - lam)
    Ls3 = lam / (mu3 - lam)

    Ls = Ls1 + Ls2 + Ls3

    Lq1 = Ls1 - lam / mu1
    Lq2 = Ls2 - lam / mu2
    Lq3 = Ls3 - lam / mu3

    Wq1 = Lq1 / lam
    Wq2 = Lq2 / lam
    Wq3 = Lq3 / lam

    Ws = Ls / lam

    print("Mean arrival rate per second : %0.4f" % lam)
    print("Service rate of Lathe Machine 1 : %0.4f" % mu1)
    print("Service rate of Lathe Machine 2 : %0.4f" % mu2)
    print("Service rate of Lathe Machine 3 : %0.4f" % mu3)

    print("Average number of objects in the system S1 : %0.2f" % Ls1)
    print("Average number of objects in the system S2 : %0.2f" % Ls2)
    print("Average number of objects in the system S3 : %0.2f" % Ls3)

    print("Average number of objects in the overall system : %0.2f" % Ls)

    print("Average number of objects in the conveyor S1 : %0.2f" % Lq1)
    print("Average number of objects in the conveyor S2 : %0.2f" % Lq2)
    print("Average number of objects in the conveyor S3 : %0.2f" % Lq3)

    print("Average waiting time in the conveyor S1 : %0.2f secs" % Wq1)
    print("Average waiting time in the conveyor S2 : %0.2f secs" % Wq2)
    print("Average waiting time in the conveyor S3 : %0.2f secs" % Wq3)

    print("Average time spent in the overall system : %0.2f secs" % Ws)

else:
    print("Warning! Objects Overflow will happen in the conveyor")

print("--------------------------------------------------------------")
```

## OUTPUT

**Sample Input:**

```text
Enter the mean inter arrival time of objects from Feeder (in secs): 12
Enter the mean inter service time of Lathe Machine 1 (in secs): 1
Enter the mean inter service time of Lathe Machine 2 (in secs): 1.5
Enter the mean inter service time of Lathe Machine 3 (in secs): 1.2
Enter the Additional time taken for the Robot (in secs): 6
```

**Sample Output:**

<img width="843" height="419" alt="image" src="https://github.com/user-attachments/assets/d610602c-5d00-4732-9d93-4b60ca9e4a76" />

## RESULT

Thus, the average number of materials in the overall system and in each conveyor, along with the waiting times in each conveyor and the average time spent in the overall system, are calculated successfully.
