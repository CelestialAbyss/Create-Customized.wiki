This wiki page is for KubeJS on 1.19.2 only, though syntax has not changed significantly enough to the point you will have to re-write everything to make your scripts work on 1.20.x.

# Introduction

First step is to install the following:

- [Visual Studio Code](https://code.visualstudio.com/)
  - **If you have not done so already, do so now.** I highly recommend using the GitHub theme. You can install it by clicking the button that looks like a 2x2 rubik's cube and the corner piece has been taken out on the left hand side of the VSCode window then searching up GitHub theme.
- [KubeJS](https://www.curseforge.com/minecraft/mc-mods/kubejs)
- [KubeJS Create](https://www.curseforge.com/minecraft/mc-mods/kubejs-create)
- [Rhino](https://www.curseforge.com/minecraft/mc-mods/rhino)
- [Architectury API](https://www.curseforge.com/minecraft/mc-mods/architectury-api)
- [ProbeJS](https://www.curseforge.com/minecraft/mc-mods/probejs)
- [ProbeJS Visual Studio Code Extension](https://marketplace.visualstudio.com/items?itemName=Prunoideae.probejs)
  - Optional, but recommended.

Might as well also install these VSCode extensions as well:

- [Github Theme](https://marketplace.visualstudio.com/items?itemName=GitHub.github-vscode-theme)
  - Optional, but recommended to match with GitHub's syntax coloring.
- [json](https://marketplace.visualstudio.com/items?itemName=ZainChen.json)
  - Optional, but recommended as it makes navigation of large `.json` files easier.

After these mods and extensions are installed, run the game **once** and make a world to generate the `kubejs` folder which is located in your Minecraft instance folder.

For context, your Minecraft Instance folder will contain the majority of the following folders:

| Folder Name | Purpose / Contents |
| --- | --- |
| config | Contains common and client side configs. |
| defaultconfig | This folder is usually empty, but is responsible for copying configs contained within it to both the instance's config folder and the world's serverconfig |
| kubejs | Where the KubeJS magic happens. |
| mods | Self-explanatory. **Contains your mods.** |
| saves | Contains your world saves. |
| screenshots | Contains your screenshots. |
| schematics | Contains all of your Create schematics in the form of `.nbt` files. |

If you see most of these folders without opening any of them, you are in the right place.

Inside the KubeJS folder, it contains the following folders and a `README.txt` file.

- `assets`
  - Here is where you put your custom item, armor, block and fluid textures.
    - Yes, you can use `.json` files for custom block models.
    - Yes, you can use `.mcmeta` files to change how your block is displayed in-game and make another color variant for deepslate for example.
- `client_scripts`
  - This is where your scripts related to tooltips, JEI modification and other client side things will go.
- `config`
  - This is where you can put `defaultoptions.txt` so you don't have to use DefaultOptions.
  - Setting the Window Title. That's the client name that shows up in the window on the top left corner if you don't know what that means.
  - Setting the client icon. Must be an `.png` file exported in 32-bit, otherwise it will cause a JVM crash.
- `data`
  - Put the `data` folder contents of your datapacks in here. It will not work if you have it like: `kubejs\data\bigcustomdatapack\`
- `exported`
  - You don't really need to worry about it. It's just where data dumps like texture atlases are well... dumped.
- `server_scripts`
  - This is where the recipe magic happens! Remember to `Ctrl + S` to save your recipe once it is finished then type /reload.
  - You can also modify item tags, loot tables, and more in here.
- `startup_scripts`
  - Scripts for your custom items, blocks, armor and fluids go in here.
  - This is where you can modify item and armor durability.

Hopefully that explains the majority of folder locations and what their purposes are.

Now let's go over what `events` are, in simplified terms.

An `event` is something that happens. For example, when the recipes event in Minecraft is called, everything in an **event listener** will be triggered. In this case since recipes are handled on the server side of things, it would use the `ServerEvents` listener with `.recipes` attached like so:

```js
ServerEvents.recipes(event => {})
```
Wait, but what does the `=>` mean? Not important, but it is needed. (It's basically short for an arrow function expression.)
As for the `{}` brackets, those will wrap around your recipes. Let's look at a good example and a bad example using recipes that I am sure you are familiar with. However, this does not dictate how you should format your code as people have different preferences for making their code look *"pretty"*. 

You may see others use `;` even though it is not needed. A quick search through KubeJS support tickets will highlight issues caused with extensive usage of them. See this [video](https://www.youtube.com/watch?v=gsfbh17Ax9I) for more clarification. 

## First Steps with Shaped Recipes

Going to explain this step by step.

1. Click between the curly brackets `{}` to move the text selector between them.
2. Press your `[Enter]` key.
3. Ensure your code looks exactly like the code block below.

```js
ServerEvents.recipes(event => {

})
```
Congratulations, you just made a new line.

4. Type `event.shaped` then press the `(` key. Visual Studio Code will automatically make a pair of parentheses.

```js
ServerEvents.recipes(event => {
    event.shaped()
})
```
Now for a quick introduction to what a `string` is.

#### Examples of Strings

| String Type | Notes |
| --- | --- |
| 'minecraft:iron_sword' | In JavaScript, single quotation marks are usually used. |
| "minecraft:iron_sword" | Double quote strings are usually used in JSON or whenever a string contains a word like `that's` or `it's` which can be commonly found in tooltips or lang files. |
| \`minecraft:iron_sword` | Backticks should **only** be used in string templates. |

5. Outputs usually come first, so that will be the first thing to type. For demonstration purposes, we will be using the Netherite Sword as the output result item. Type `'minecraft:netherite_sword'`. **You will notice that VSCode automatically types a pair of single / double / backtick quotes for you so you don't have to type it twice.**
6. After writing the item ID string, write a `,` comma after the string.
7. Press Space, then press the `[` bracket key. Again, VSCode will add the closing `]` automatically for you.

Check the code below if it is matching.

```js
ServerEvents.recipes(event => {
    event.shaped('minecraft:netherite_sword', [])
})
```
- To elaborate on what `[]` is, it's basically an array. Think of it as a bunch of boxes of soda cans bunched up together.

8. Like what was done previously with the `ServerEvents.recipes` listener, make a new line between the two `[]` brackets. This will define where the ingredients are placed in the 3x3 crafting grid. Check if your code looks like the example below.

```js
ServerEvents.recipes(event => {
    event.shaped('minecraft:netherite_sword', [
        
    ])
})
```
> [!NOTE]
> Alignment is automatically handled by KubeJS, so all you need to do is define where the ingredients are.

9. Now we're going to slot the little keys in our printing press typer like ye olden days as a **string array** `[]` with multiple "rows".
10. After writing the grid out, make an object `{}` after typing a comma after the closing bracket of the string array `[]`.

```js
ServerEvents.recipes(event => {
    event.shaped('minecraft:netherite_sword', [
        'D',
        'D',
        'S'
    ], {})
})
```
- Spaces are interpreted as blank spaces.
- Letters, numbers and some special characters are accepted*.
  - Numbers and special characters have to be written as strings in the object `{}` where the items are defined.

### Shaped Recipe Examples

Do this:
- Use a single recipe event listener to wrap around all of your recipes.
- Use a recipe ID so that KubeJS does not have to autogenerate a random recipe ID. **This makes it easier to see what recipe failed if you made a mistake**.

```js
ServerEvents.recipes(event => {
    event.shaped('minecraft:iron_sword', [
        'I',
        'I',
        'S'
    ], {
        I: 'minecraft:iron_sword',
        S: 'minecraft:stick'
    }).id('minecraft:iron_sword')
    event.shaped('minecraft:bow', [
        'ST ',
        'S T',
        'ST '
    ], {
        S: 'minecraft:string',
        T: 'minecraft:stick'
    }).id('minecraft:bow')
    event.shaped('4x minecraft:stick', [
        'P',
        'P'
    ], {
        P: '#minecraft:planks'
    }).id('minecraft:stick')
    event.shaped('16x minecraft:glass_pane', [
        '###',
        '###'
    ], {
        '#': 'minecraft:glass'
    }).id('minecraft:glass_pane')
})
```

**DO NOT** do this:

- DO NOT use multiple event listeners for recipes.
- DO NOT leave your recipe IDs blank.

```js
ServerEvents.recipes(event => {
    event.shaped('minecraft:iron_sword', [
        'I',
        'I',
        'S'
    ], {
        I: 'minecraft:iron_sword',
        S: 'minecraft:stick'
    })
})

ServerEvents.recipes(event => {
    event.shaped('minecraft:bow', [
        'ST ',
        'S T',
        'ST '
    ], {
        S: 'minecraft:string',
        T: 'minecraft:stick'
    }) 
})

ServerEvents.recipes(event => {
    event.shaped('4x minecraft:stick', [
        'P',
        'P'
    ], {
        P: '#minecraft:planks'
    })
})
```