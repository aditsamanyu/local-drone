# Micro ESP Security Drone

A tiny ESP-based indoor drone that watches over your home. Call it from any room, and it flies there with its camera to keep an eye on things.

> **Status:** Early development. The v1 frame is modelled; the features below describe the planned design.

![Drone v1 frame](drone_v1.png)

## How it works

1. **Call:** A microphone in each room listens for your call.
2. **Fly:** The drone is summoned to that room.
3. **Locate:** Three IR blasters in each room let the drone estimate its position.
4. **Monitor:** The onboard camera watches the room.

## Planned features

- Voice calling from any room, with configurable room microphones
- Indoor position estimation using IR, without GPS
- Onboard camera for home monitoring
- Micro-sized quadcopter frame

## System overview

| Part | Location | Role |
|---|---|---|
| ESP controller | Drone | Flight and control |
| Camera | Drone | Monitoring |
| IR receivers | Drone | Detect the room's IR signals |
| 3 × IR blasters | Each room | Position reference |
| Microphone | Each room | Calls the drone |

## Frame (v1)

- Layout: quadcopter (X frame)
- Model size: about 52 × 52 × 22 mm, without propellers
- File: [`drone_v1.stl`](drone_v1.stl)

## Roadmap

- [x] First frame design
- [x] Choose electronics (ESP board, camera, motors, battery, sensors)
- [ ] Stable hover
- [ ] IR position estimation
- [ ] Camera streaming
- [ ] Room microphones and calling
- [ ] Flying between rooms

## Privacy

The system uses cameras and microphones inside a home. Tell the people who live or visit there, and keep the video and audio access protected.
