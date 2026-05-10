## Hi there 👋
I'm Matt, a Computer Science student at **Keele University** and a Robotics enthusiast.

I have been teaching myself the skills required to develop custom hardware for my robotics projects. This repository documents the evolution of a platform that began as a foundational Instructables.com design but has since undergone significant engineering redesigns to meet more demanding operational requirements.

**Project Evolution & Engineering Challenges**
While the project started with a foundational design, I have undertaken significant redesigns to meet specific engineering requirements:

**Mechanical Engineering**: Redesigned several 3D-printed components to improve chassis integrity and accommodate specific hardware constraints, including a custom battery mounting system.

**Communication & Protocol Design**: Integrated LoRa for long-range telemetry via a custom-built handheld controller. I designed a bespoke packet structure to optimise for Time-on-Air (ToA) restrictions and am currently integrating Wi-Fi HaLow to support high-bandwidth sensor data streaming.

**Power Distribution**: Developed a custom power system to isolate sensitive logic circuits from high-current motor control circuits, ensuring system stability during high-torque manoeuvres.

**Sensor Capability**: Integrated LiDAR for mapping and future SLAM implementation, alongside Thermal and Optical imaging to support heat-source detection and Human-in-the-loop (HITL) navigation.

**System Architecture**: Shifted the project scope from a basic walking exercise to a sophisticated mobile sensor platform, utilizing a more complex core to manage the expanded sensor suite and concurrent processing tasks.
<!--
**mattjbaxter/mattjbaxter** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
