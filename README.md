# Mohammed Al-Sanabani

**HTW Berlin · Idea Creator & Research Lead, Body Explorer**

I am interested in interactive systems that help people learn through participation. My work on Body Explorer brings together an original project concept, research and collaboration on a natural user interface for children.

## Body Explorer

**An educational game where children learn about their bodies through movement and play.**

Body Explorer is a webcam-based game for children aged roughly three to seven. The game gives a spoken instruction such as “Touch your nose.” The child responds in front of the camera, and the application recognises the movement and provides feedback. Their own body becomes the way they interact with the learning activity.

Developed as a team project for the Natural User Interfaces course at HTW Berlin, Body Explorer explores how computer vision can make learning active, playful and accessible with an ordinary webcam.

### My idea

I originated the central concept of Body Explorer. I proposed using body recognition to help young children learn to identify parts of their own bodies through physical interaction, spoken guidance and encouraging feedback.

While exploring possible applications of natural user interfaces, I chose to focus on children and their opportunities for learning through play. I wanted the project to address a need that mattered to me, with the child's curiosity and experience guiding the concept.

### Why I focused on children

My motivation came from concern for children who have limited opportunities for attentive, guided play and learning at home. I wanted to explore how an interactive activity could encourage them to move, learn and engage with their surroundings.

That led to an experience built around simple prompts and physical responses. A child can listen, try a movement and receive feedback that helps them understand what to do next. My aim was to create an additional opportunity for playful learning and body awareness.

### My role and contributions

**Idea Creator & Research Lead**

- **Created the core concept.** I introduced the idea of a body-awareness learning game for children and the motivation for choosing that audience.
- **Led the research direction.** I helped shape the project's focus around young learners and the educational possibilities of natural interaction.
- **Worked on non-functional requirements.** I was assigned the team's task defining qualities of the system beyond its individual features.
- **Contributed to shared technical work.** I was a co-assignee on system architecture and body-part touch recognition tasks with other members of the team.

Body Explorer was developed collaboratively. My contribution as idea creator and research leader formed part of the team's combined work across research, interaction design, architecture and implementation.

[Requirements task](https://github.com/NUI-Body-Recognition-System/body-explorer-mvp/issues/3) · [Shared architecture task](https://github.com/NUI-Body-Recognition-System/body-explorer-mvp/issues/2) · [Shared recognition task](https://github.com/NUI-Body-Recognition-System/body-explorer-mvp/issues/11)

### The experience the team built

| Feature | How it supports the experience |
| --- | --- |
| Webcam-based interaction | Children respond using their own movements |
| Body, hand and face tracking | The game checks touches against recognised landmarks |
| Spoken prompts in five languages | Instructions guide the child through the activity |
| Three difficulty levels | Different pacing supports progression through the game |
| Tutorial, badges and feedback | Guidance and encouragement help children participate |
| On-device processing and offline support | Recognition runs locally, with offline use after loading |

### Technology

The application uses **JavaScript, MediaPipe and Three.js**, with **Web Workers** for landmark tracking, **Web Audio** for sound and **Vite** for development and builds. PWA features support offline use.

MediaPipe tracks body, hand and face landmarks. The game compares the child's fingertip position with the requested body part and checks that contact is held long enough to register a response.

### Explore the project

[Body Explorer repository](https://github.com/NUI-Body-Recognition-System/body-explorer-mvp) · [NUI Body Recognition System organization](https://github.com/NUI-Body-Recognition-System)
