# 1. Introduction
## 1.1.	Purpose

> The purpose of this Software Design Document (SDD) is to detail the architectural and system design of the project titled as “Primath”. The scope of this project is the complete mathematics misconceptions and make entertainment a part of it. The concept of serious games allows using games for a primary purpose other than pure entertainment [1]. Primath is a serious game which runs on web site.
>
> The target audience of this project is kids on primary education. This game will create an opportunity to learn and practice on the different mathematic miss concepts techniques. Primath aims to combine this process with entertainment. To provide a better understanding, this SDD includes various diagrams such as UML class diagram, activity diagram, and use case realization diagram.

## 1.2.	Scope

>This document contains the whole definition of the design of Primath. To choose the games that are suitable for the purpose depending on the level of education, detailed research is going to be made.
>
>Unity Game Engine will be used to make this game. Coding and designing parts of production will be made by using Unity. As an IDE, we will be working on Visual Studio and as an programming language C# will be used.
>
>For the design part, we will use assets from Unity Asset Store. Also we might download free-to-use 2D pictures using any search engine.
>
>The games will be held for the first 4 grades. Each game will be prepared in accordance with one of the achievements determined by the ministry of national education. There will also be an information box on the games that describes the achievement in writing so that the teacher can see that achievement.

## 1.3.	Glossary

| TERM | DEFINITION |
|   ---   |   ---   |
|SERIOUS GAMES| A serious game or applied game is a game designed for a primary purpose other than pure entertainment [2].|
|SDD| Software Design Document|
|UML DIAGRAM| The Unified Modeling Language (UML) is a general-purpose, developmental, modeling language in the field of software engineering that is intended to provide a standard way to visualize the design of a system [3].|
|UNITY| Unity is a cross-platform game engine developed by Unity Technologies [4].|
|SPRITE| Sprites are simple 2D objects that have graphical images (called textures) on them [5].|
|UX| User Experience (UX) Design (UXD, UED, or XD) is the process of creating evidence-based, interaction designs between human users and products or websites [6].|
|UI| User interface (UI) is the space where interactions between humans and machines occur [7].|
|ASSET| A Unity asset is an item that you can use in your game or Project [8].|
|SCRIPT| Unity allows you to create your own Components using scripts. These allow you to trigger game events, modify Component properties over time and respond to user input in any way you like [9].|
|TEXTURES| Unity recognizes any image or movie file in a 3D project’s Assets folder as a Texture (in 2D projects, they are saved as Sprites) [10].|

## 1.4.	Overview of Document

>The second part of this document describes the Architectural Design of the project. There is also a UML class diagram of the game system and its architectural design. The third part is Use Case Realization. In this section, the block diagram of the system is drawn and briefly explained. The last part is about the Environment.

# 2. Architecture Design

## 2.1.	System Design Approach

>As a group, we meet every week at Discord to set weekly missions. Every weekend, we clarified our work not only by bringing it together, but by discussing the unclear parts of the work done together. When everyone is satisfied with each other's work, we divide the parts we do and complete the work in that way. That way, we meet two or three times a week.
>
>The Primath can be play on a website, Unity has WebGL application to make games suitable for websites. Game will be embedded into server, server of website, then it will make bridge between game and player inputs.

### 2.1.1. Class Diagram

>![SDD-ClassDiagram](https://github.com/krtemre/Ceng407-ProjectPictures/blob/main/SDD-ClassDiagram.png)

## 2.2.	Architecture Design of Application

### 2.2.1. Main Menu

>**Summary:** This system is used by the player. Players can choose a game play, can go to the options menu, can go to the glossary, to choose or get jokers from it.
>
>**Actor: Player**
>
>**Precondition:** The player must have initial information and must be online on website which the Primath embedded.
>
>**Basic Sequence:**
>•    Player must be online on website which the Primath embedded.
>
>•    The player must have initial information.
>
>•    The player can choose gameplay to choose class.
>
>•    The player can go to the options menu.
>
>•    The player can go to the glossary and choose or get jokers.
>
>•    The player can exit from the application.
>
>**Exception:** None.
>
>**Post Conditions:** None

### 2.2.2. Settings Menu

>**Summary:** Player can adjust audio settings of the game.
>
>**Actor:** Player
>
>**Precondition:** Player must be on the main menu or in-game to open up settings menu.
>
>**Basic Sequence:**
>
>•	The player can adjust the music volume.
>
>•	The player can adjust the master volume.
>
>•	The player can apply changes.
>
>**Exception:** None
>
>**Post Conditions:** Any applied changes are saved.
>
>**Priority:** Medium
>
>
