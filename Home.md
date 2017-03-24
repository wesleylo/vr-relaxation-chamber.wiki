# Virtual Reality Relaxation Chamber
## Overview
At a high level, the VR Relaxation Chamber game will provide relief to someone suffering from an over-stimulating environment. It will feature two scenes. The first scene will be a room inspired by traditional Japanese interior design. The room will minimalistic. It will feature a few interactable objects to play around with. These objects will only require a low level of engagement; they will be meditative and give the user a sense of control. Ideas for objects include a lava lamp with fluid that will gravitate towards a user’s hand if touched or a machine that blows out poppable bubbles. We will implement more objects as we have time after we get our core objects working. The second scene will be a zen garden that the user can access by walking out of a door. Low poly rocks and trees will surround the garden to form a boundary for the scene. Users will be able to pick up a rake to manipulate sand or pick up and reposition rocks in any way that pleases them. The aspect of the game is to calm someone who is feeling overwhelmed by providing an escape route to an environment that is peaceful, meditative, and not over-stimulating.

## Target Users
The target audience will be people who reside anywhere on the autism spectrum, people with Asperger's syndrome, dementia, or Alzheimer's disease, and anyone else who could benefit from this type of device. Considerations for these users include using muted colors, using low poly 3D models, and not having characters/avatars. We are talking with someone who has two children with autism.
￼
Her son is high-functioning while her daughter expresses herself at a six-year-old level. She explains that both of her children need a product like this because over- stimulation from their environments causes them extreme anxiety. She wishes something like our product had been available when her children were growing up because she would have used it when they became upset on a shopping trip or restaurant visit.

## Flow Diagram
￼![welcome](https://github.com/wesleylo/VR-therapy-chamber/raw/master/img/2.png)

The game will be playable offline from anywhere such as a user’s bedroom. The user will put on their headset, put on their headphones, and pick up their hand controls. The user will load SteamVR and select our game from their library.

![use-case-scenario](https://github.com/wesleylo/VR-therapy-chamber/raw/master/img/1.png)

￼The game begins with a welcome screen that will have links to an about, achievements, and settings screen. A user may click on the enter button to start the game, or the game will automatically start after 10 seconds to allow for less load on the user. The about screen will describe the purpose of the game and how it is played. The achievement screen will list various preset achievements that the user has earned. In the settings screen, a user may enable/disable game objects or features if they are perhaps too stimulating. Also in the settings screen, a user may enable/disable achievements, the auto start feature, or saving of the game state.

￼![scene1](https://github.com/wesleylo/VR-therapy-chamber/raw/master/img/3.png)

Interact with various objects within the room, or venture outside. A user may teleport throughout the scene if there are space constraints in the physical world.

￼![scene2](https://github.com/wesleylo/VR-therapy-chamber/raw/master/img/4.png)

Pick up the rake and use it to manipulate sand, or pick up and move rocks. Play with an interactable cat that will meow or roll on the floor if pet. When constraints for an achievement are satisfied, a notification will pop up.

## ￼Technologies and Hardware
We plan to use the Unity game engine to create our game and will code in C#. We chose Unity for its free licensing which allows us to maintain ownership of the content. We will use VRTK, a toolkit for Unity with solutions for scripting locomotion and interactions with objects such as grabbing. VRTK supports VR headset simulation which will aid debugging. We will build the project for use with the HTC Vive headset because of its hand controllers and processing power, but
VRTK supports the SDKs for the Oculus Rift and Google Cardboard/Daydream as well. Both UNC-CH’s computer science and journalism schools have the HTC Vive that we may use for debugging. The game will be available for free in the Steam Store.

Because our team has little to no experience developing with virtual reality, our plan is subject to change if a better solution presents itself. Other options we have are using the Unreal Engine, which doesn’t have as liberal licensing. We could utilize augmented reality, but that would most likely be too buggy and less immersive. We could build the project for use with a cheaper, more available headset such as the Google Cardboard, but then we don’t have hand controllers or as much processing power.

## Team Logistics
Our team is comprised of John Blackwell (sheriff) and Wesley Lo (weslo). John will be the point person in charge of finding clients to gain product insight from. He will also be responsible his share of the code. Wesley will be the technical lead. Our team will collaborate on the design vision and will use Github to share and maintain our codebase.