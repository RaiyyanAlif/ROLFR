# Section 5 — Algorithm & Flowchart

```mermaid
flowchart TD

    subgraph Initialization
        Start([Start]) --> Setup[Setup pins and serial]
        Setup --> Wait[Wait 2s]
        Wait --> Loop([Main Loop])
    end

    subgraph mainLoop[Main Loop - followLine]
        Loop --> ReadSensors[Read 8 IR Sensors\nA0–A7 via threshold=500]
        ReadSensors --> AllOff{All sensors off?}

        AllOff -->|Yes| ZigzagRecovery
        AllOff -->|No| JunctionCheck{Junction\ndetected?}

        JunctionCheck -->|Yes| HandleJunction
        JunctionCheck -->|No| PID

        subgraph ZigzagRecovery[Zigzag Recovery]
            ZZ1[Record sensor states\nto memory buffer] --> ZZ2[Move slowly forward]
            ZZ2 --> ZZ3{All sensors\nstill off?}
            ZZ3 -->|No| ZZ2
            ZZ3 -->|Yes| ZZ4[Brake]
            ZZ4 --> ZZ5{Last line side\nin memory?}
            ZZ5 -->|Left| ZZ6[Left rotate]
            ZZ5 -->|Right| ZZ7[Right rotate]
        end

        subgraph HandleJunction[Junction Handler]
            J1{Junction type?} -->|LEFT_TURN| J2[Go straight\nor left rotate]
            J1 -->|RIGHT_TURN| J3[Left rotate\nor go straight]
            J1 -->|CROSS| J4[Left or right\nrotate by priority]
            J1 -->|LEFT_ROTATION| J5[Left rotate]
            J1 -->|RIGHT_ROTATION| J6[Right rotate]
        end

        subgraph PID[PID Line Following]
            P1[Calculate weighted error\nposition = weightedSum / count\nerror = position − 3500] --> P2[Compute PID\nKp=25, Ki=0.5, Kd=8\noutput = Kp·e + Ki·i + Kd·d / 10]
            P2 --> P3[Set motor speeds\nleft = baseSpeed − PID\nright = baseSpeed + PID]
            P3 --> P4[Constrain to −200..200]
            P4 --> P5[Drive motors via L298N\nPWM on ENA and ENB]
        end

        ZZ6 --> Delay[delay 10ms]
        ZZ7 --> Delay
        J2 --> Delay
        J3 --> Delay
        J4 --> Delay
        J5 --> Delay
        J6 --> Delay
        P5 --> Delay
        Delay --> Loop
    end
```
