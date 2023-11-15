
Dit deeltaak hoort bij gedragscriteria (1.4.3)

> **Bedenkt en implementeert eenvoudige frontend code en gebruikt daarbij de fundamentele principes van het web.**


# Analyseren

Ik ga in dit opdracht de gegeven layouts proberen na te doen met gebruik van grid en flexbox in CSS. Dit word gedaan om meer over grids en flexboxes te leren en oefen ze te gebruiken bij het maken van de website layout.  

![](https://github.com/fdnd-task/layout-in-css/blob/main/src/assets/layouts.png).

# Ontwerpen

## Breakdown schetsen:

### Basic layout
<details><summary>Basic layout schetsen</summary>  
  
### Layout 1  

![IMG_5639-1 Medium](https://github.com/aliceafanasieva/layout-in-css/assets/66431299/61034618-c9db-4b38-84a4-ca6076fdd05c)  

### Layout 2, 3  

![IMG_5636 Medium](https://github.com/aliceafanasieva/layout-in-css/assets/66431299/bd95617c-95f8-40ff-89dd-f1cd91d4fb87)  

### Layout 4, 5, 6  
![IMG_5637 Medium](https://github.com/aliceafanasieva/layout-in-css/assets/66431299/2b4df68a-0bfd-4720-8d15-600d2f94b943)

### Layout 7, 8, 9  

![IMG_5638 Medium](https://github.com/aliceafanasieva/layout-in-css/assets/66431299/d77ee57a-4d7c-4cf4-baee-8fe3b6904221)  

</details>

# Bouwen

### basic-layout-1  
<img width="546" alt="image" src="https://github.com/aliceafanasieva/layout-in-css/assets/66431299/06bd6cd8-5405-48dc-a782-1a36e4eff83c">  

<details><summary>Code Layout 1</summary>
`  

    * {
    box-sizing: border-box;
    }
  
    body {
      min-height: 96vh;
      display: flex;
      margin: 1rem;
    }
  
    container {
      margin: 0 auto;
      --max-width: 50rem;
      width: min(100%, var(--max-width));
      font-family: sans-serif;
      display: grid;
      grid-gap: 1rem;
      grid-template-columns: 1fr 1fr 5fr 1fr;
      grid-template-rows: 2fr 5fr 1fr;
      grid-template-areas: 
      "top top top top"
      "left left right right"
      "bottom bottom bottom bottom";
    }
  
    container > * {
      padding: 1em;
    }
  
    header {
      grid-area: top;
      background-color: rgb(84, 138, 255);
    }
  
    main {
      grid-area: right;
      background-color: rgb(255, 235, 58);
    }
  
    nav {
      grid-area: left;
      background-color: rgb(255, 63, 69);
    }
  
    footer {
      grid-area: bottom;
      background-color: rgb(113, 111, 108);
    }
`
</details>

### basic-layout-2  
<img width="546" alt="image" src="https://github.com/aliceafanasieva/layout-in-css/assets/66431299/ef9e4f12-f300-47c6-8d64-cfba8a0f7a47">
  
<details><summary>Code Layout 2</summary>  
`
    * {
      box-sizing: border-box;
    }
  
    body {
      min-height: 96vh;
      display: flex;
      margin: 1rem;
    }
  
    container {
      margin: 0 auto;
      --max-width: 50rem;
      width: min(100%, var(--max-width));
      font-family: sans-serif;
      display: grid;
      grid-gap: 1rem;
      grid-template-columns: 1fr 1fr 5fr 1fr;
      grid-template-rows: 2fr 0.75fr 5fr 1fr;
      grid-template-areas:
          "top top top top"
          "center center center center"
          "middle middle middle middle"
          "bottom bottom bottom bottom";
    }
  
    container > * {
      padding: 1em;
    }
  
    header {
      grid-area: top;
      background-color: rgb(84, 138, 255);
    }
  
    main {
      grid-area: middle;
      background-color: rgb(255, 235, 58);
    }
  
    nav {
      grid-area: center;
      background-color: rgb(255, 63, 69);
    }
  
    footer {
      grid-area: bottom;
      background-color: rgb(113, 111, 108);
    }  
`
</details>  

### basic-layout-3  

<img width="546" alt="image" src="https://github.com/aliceafanasieva/layout-in-css/assets/66431299/322256af-0d33-4e09-adfc-90fe18b50967">
  
<details><summary>Code Layout 3</summary>
`  

    * {
    box-sizing: border-box;
  }
  
    body {
      min-height: 96vh;
      display: flex;
      margin: 1rem;
    }
  
    container {
      margin: 0 auto;
      --max-width: 50rem;
      width: min(100%, var(--max-width));
      font-family: sans-serif;
      display: grid;
      grid-gap: 1rem;
      grid-template-columns: 1fr 1fr 1fr 1fr;
      grid-template-rows: 5fr 1fr 1fr;
      grid-template-areas:
          "top top top top"
          "middle middle middle middle"
          "left left right right";
    }
  
    container > * {
      padding: 1em;
    }
  
    header {
      grid-area: right;
      background-color: rgb(84, 138, 255);
    }
  
    main {
      grid-area: top;
      background-color: rgb(255, 235, 58);
    }
  
    nav {
      grid-area: left;
      background-color: rgb(255, 63, 69);
    }
  
    footer {
      grid-area: middle;
      background-color: rgb(113, 111, 108);
    }
`
</details>

### basic-layout-4  

<img width="546" alt="image" src="https://github.com/aliceafanasieva/layout-in-css/assets/66431299/f42d86f6-e6f1-4e81-a659-fd53acdb1d50">

  
<details><summary>Code Layout 4</summary>
`  

    * {
    box-sizing: border-box;
  }
  
    body {
      min-height: 96vh;
      display: flex;
      margin: 1rem;
    }
  
    container {
      margin: 0 auto;
      --max-width: 50rem;
      width: min(100%, var(--max-width));
      font-family: sans-serif;
      display: grid;
      grid-gap: 1rem;
      grid-template-columns: 1fr 1fr 1fr 1fr;
      grid-template-rows: 5fr 5fr;
      grid-template-areas:
          "top top top left"
          "middle middle middle right";
    }
  
    container > * {
      padding: 1em;
    }
  
    header {
      grid-area: right;
      background-color: rgb(84, 138, 255);
    }
  
    main {
      grid-area: top;
      background-color: rgb(255, 235, 58);
    }
  
    nav {
      grid-area: left;
      background-color: rgb(255, 63, 69);
    }
  
    footer {
      grid-area: middle;
      background-color: rgb(113, 111, 108);
    }
`
</details>


### basic-layout-5  

<img width="546" alt="image" src="https://github.com/aliceafanasieva/layout-in-css/assets/66431299/639366f1-47e6-44df-80ca-c526ca185257">
  
<details><summary>Code Layout 5</summary>
`  

    * {
      box-sizing: border-box;
    }
  
    body {
      min-height: 96vh;
      display: flex;
      margin: 1rem;
    }
  
    container {
      margin: 0 auto;
      --max-width: 50rem;
      width: min(100%, var(--max-width));
      font-family: sans-serif;
      display: grid;
      grid-gap: 1rem;
      grid-template-columns: 1fr 1fr 1fr 1fr;
      grid-template-rows: .2fr 1fr .1fr;
      grid-template-areas:
          "top top top top"
          "left left right right"
          "left left bottom bottom";
    }
  
    container > * {
      padding: 1em;
    }
  
    header {
      grid-area: top;
      background-color: rgb(84, 138, 255);
    }
  
    main {
      grid-area: left;
      background-color: rgb(255, 235, 58);
    }
  
    nav {
      grid-area: right;
      background-color: rgb(255, 63, 69);
    }
  
    footer {
      grid-area: bottom;
      background-color: rgb(113, 111, 108);
    }
`
</details>

### basic-layout-6  
<img width="546" alt="image" src="https://github.com/aliceafanasieva/layout-in-css/assets/66431299/6abdda77-3faa-4443-a28d-d4fd9512e41f">
  
<details><summary>Code Layout 6</summary>  

`  
  * {
    box-sizing: border-box;
  }

  body {
    min-height: 96vh;
    display: flex;
    margin: 1rem;
  }

  container {
    margin: 0 auto;
    --max-width: 50rem;
    width: min(100%, var(--max-width));
    font-family: sans-serif;
    display: grid;
    grid-gap: 1rem;
    grid-template-columns: 1fr 2fr 1fr;
    grid-template-rows: .2fr 1.5fr;
    grid-template-areas:
        "top top right"
        "left middle right";
  }

  container > * {
    padding: 1em;
  }

  header {
    grid-area: top;
    background-color: rgb(84, 138, 255);
  }

  main {
    grid-area: middle;
    background-color: rgb(255, 235, 58);
  }

  nav {
    grid-area: left;
    background-color: rgb(255, 63, 69);
  }

  footer {
    grid-area: right;
    background-color: rgb(113, 111, 108);
  }  
`

</details>

### basic-layout-7  
<img width="546" alt="image" src="https://github.com/aliceafanasieva/layout-in-css/assets/66431299/7d10c846-3ec2-4f58-9abf-dd0374ca4687">
<details><summary>Code Layout 7</summary>  
`  

    * {
      box-sizing: border-box;
    }
  
    body {
      min-height: 96vh;
      display: flex;
      margin: 1rem;
    }
  
    container {
      margin: 0 auto;
      --max-width: 50rem;
      width: min(100%, var(--max-width));
      font-family: sans-serif;
      display: grid;
      grid-gap: 1rem;
      grid-template-columns: 1.5fr 1fr 1fr 1fr;
      grid-template-rows: .2fr 1fr .1fr;
      grid-template-areas:
          "right top top top"
          "right middle middle middle"
          "right bottom bottom bottom";
    }
  
    container > * {
      padding: 1em;
    }
  
    header {
      grid-area: top;
      background-color: rgb(84, 138, 255);
    }
  
    main {
      grid-area: middle;
      background-color: rgb(255, 235, 58);
    }
  
    nav {
      grid-area: right;
      background-color: rgb(255, 63, 69);
    }
  
    footer {
      grid-area: bottom;
      background-color: rgb(113, 111, 108);
    }`
</details>  

### basic-layout-8  
<img width="546" alt="image" src="https://github.com/aliceafanasieva/layout-in-css/assets/66431299/044db921-1531-41db-833b-0b75520e67f9">
<details><summary>Code Layout 8</summary>
`  
* {
    box-sizing: border-box;
  }
  
    body {
      min-height: 96vh;
      display: flex;
      margin: 1rem;
    }
  
    container {
      margin: 0 auto;
      --max-width: 50rem;
      width: min(100%, var(--max-width));
      font-family: sans-serif;
      display: grid;
      grid-gap: 1rem;
      grid-template-columns: 1fr 1fr 1fr;
      grid-template-rows: .75fr 2fr;
      grid-template-areas:
          "top top top"
          "right middle left ";
    }
  
    container > * {
      padding: 1em;
    }
  
    header {
      grid-area: top;
      background-color: rgb(84, 138, 255);
    }
  
    main {
      grid-area: middle;
      background-color: rgb(255, 235, 58);
    }
  
    nav {
      grid-area: right;
      background-color: rgb(255, 63, 69);
    }
  
    footer {
      grid-area: left;
      background-color: rgb(113, 111, 108);
    }`
</details>

### basic-layout-9  
<img width="546" alt="image" src="https://github.com/aliceafanasieva/layout-in-css/assets/66431299/c6285bb5-d815-48a1-b410-92747966bdab">
  
<details><summary>Code Layout 9</summary>  
`  
* {
    box-sizing: border-box;
  }
  
    body {
      min-height: 96vh;
      display: flex;
      margin: 1rem;
    }
  
    container {
      margin: 0 auto;
      --max-width: 50rem;
      width: min(100%, var(--max-width));
      font-family: sans-serif;
      display: grid;
      grid-gap: 1rem;
      grid-template-columns: 1fr 1fr 1fr 1fr;
      grid-template-rows: .5fr 2fr .3fr;
      grid-template-areas:
          "left right right right"
          "middle middle middle middle"
          "bottom bottom bottom bottom";
    }
  
    container > * {
      padding: 1em;
    }
  
    header {
      grid-area: left;
      background-color: rgb(84, 138, 255);
    }
  
    main {
      grid-area: middle;
      background-color: rgb(255, 235, 58);
    }
  
    nav {
      grid-area: right;
      background-color: rgb(255, 63, 69);
    }
  
    footer {
      grid-area: bottom;
      background-color: rgb(113, 111, 108);
    }`


