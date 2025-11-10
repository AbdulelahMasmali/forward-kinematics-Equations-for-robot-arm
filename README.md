# forward-kinematics-Equations-for-robot-arm


<img width="683" height="493" alt="image" src="https://github.com/user-attachments/assets/aa6ec61a-cf69-4644-af03-bdb1cab97763" />

The task is to write the forward kinematics equations for a robot arm.
The joint angles are not given, so I will assume them.

Link 1: length = 15 cm, angle θ₁ = 80°

Link 2: length = 10 cm, angle θ₂ = 40°

Link 3: length = 4 cm, angle θ₃ = 30°

<img width="310" height="270" alt="image" src="https://github.com/user-attachments/assets/8092cc8a-ffa2-430e-a765-00acb1f914d2" />

Equations

x = L1·cos(θ₁) + L2·cos(θ₁ + θ₂) + L3·cos(θ₁ + θ₂ + θ₃)

y = L1·sin(θ₁) + L2·sin(θ₁ + θ₂) + L3·sin(θ₁ + θ₂ + θ₃)

given

L1 = 15 cm, θ₁ = 80°

L2 = 10 cm, θ₂ = 40°

L3 = 4 cm, θ₃ = 30°

angle sums

θ₁ + θ₂ = 120°

θ₁ + θ₂ + θ₃ = 150°

computed terms

L1·cos(80°) = 2.60472 cm

L2·cos(120°) = −5.00000 cm

L3·cos(150°) = −3.46410 cm

L1·sin(80°) = 14.77212 cm

L2·sin(120°) = 8.66025 cm

L3·sin(150°) = 2.00000 cm

final postion

x ≈ −5.85938 cm

y ≈ 25.43237 cm
