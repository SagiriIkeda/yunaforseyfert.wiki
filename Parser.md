> *An **args parser for text commands**, which adds various syntax for more convenient use.*  
> 
> <img src="https://i.imgur.com/cRrLoG2.gif" width="100%" />

## Installation

After you install `yunaforseyfert` you need to import `Yuna` like this:

```js
import { Yuna } from "yunaforseyfert";
```

Then, you need to add it as seyfert's argsParser, as follows:

```js
import { Client, definePlugins } from "seyfert";
import { Yuna } from "yunaforseyfert";

const client = new Client({
    plugins: definePlugins(
        Yuna.plugin({
            // ...
            parser: {
                // Here are the settings, but that will be explained below
            }, // or simply parser: true to enable it with default settings,
        }), 
    ),
});

```

And now, the magic will begin!

## How this works, and what do?

Let's say you have the following command

```js
const options = {
  first: createStringOption({
    description: "Penguins are life",
    required: true
  }),
  second: createStringOption({
    description: "Do you know i love penguins?",
    required: true
  })
}

@Declare({
  name: 'test',
  description: 'Test command'
})
@Options(options)
export default class TestCommand extends Command {
  async run(ctx: CommandContext<typeof options>) { 
    const { first, second } = ctx.options;

    const embed = new Embed({
        title: "Parsed!",
        fields: [
            {
                name: "First",
                value: first
            },
            {
                name: "Second",
                value: second
            }
        ]
    })

    await ctx.write({
      embeds: [embed]
    });
  }
}
```

The command has two options `first` and `second`, in that order.

For the parser, each word counts as an option, and will be added in the order of the command. That is, if we use the command in the following way:

<img src="https://i.imgur.com/xdpSRIg.png" width="100%" />

`ctx.options` will be return 
```json
{
    "first": "Hellow!",
    "second": "penguin"
}
```

But, if i want to use more than one word?

You can use the following syntax

`"your words"` `'your beutiful sentence'` **\`penguin world\`**

<img src="https://i.imgur.com/Us2zi3V.png" width="100%" />

it will return 

```json
{
    "first": "your words",
    "second": "your beatiful sentence"
}
```
Another case is that the option is the last or only one, in this case it will not be necessary to use "" and all the remaining content will be taken as the option. Example:

<img src="https://i.imgur.com/MayfQbj.png" width="100%" />

### Named Syntax

**What if I want to use the options in the order I want or need?**

You can use the following syntaxes:

`--option` content

`-option` content

`option:` content

Like this.

<img src="https://i.imgur.com/6olfDEu.png" width="100%" />

Also, if an option is of type `Boolean` , when used with only the `-option` or `--option` syntax with nothing else following it, it will return true. Example:

<img src="https://i.imgur.com/T8JwCdY.png" width="100%" />

```jsonc
{
  "first": "hello",
  "devmode": "true" // will later be converted to true.
}
```

### Escaping characters

You can escape any special character or syntax, if you need to, using `\`

<img src="https://i.imgur.com/i1SROrV.png" width="100%"/>

this will return:

```json
{
    "first": "hey!",
    "second": "how are you? --second well."
}
```
also this works with 

`"` `'` `\``

`=` `:` `-` `--` *(in named options)*

`/` *(in urls, like https://)*

## Config
The configurations allow changing the behavior of the parser; this is done when using `Yuna.plugin` or `Yuna.parser` The allowed ones are as follows:

```ts
Yuna.plugin({
    parser: {
        /**
         * this only show console.log with the options parsed.
         * @default {false} */
        logResult: false,
        /** syntaxes enabled */
        syntax: {
            /** especify what longText tags you want
             *
             * " => "penguin life"
             *
             * ' => 'beautiful sentence'
             *
             * ` => `Eve『Insomnia』 is a good song`
             *
             * @default 🐧 all enabled
             */
            longTextTags: ['"', "'", "`"],
            /** especify what named syntax you want
             *
             *  -  => -option content value
             *
             *  -- => --option content value
             *
             *  :  => option: content value
             *
             * @default 🐧 all enabled
             */
            namedOptions: ["-", "--", ":"]
        },

        /**
         * Turning it on can be useful for when once all the options are obtained,
         * the last one can take all the remaining content, ignoring any other syntax.
         * @default {false}
         */
        breakSearchOnConsumeAllOptions: false,

        /**
         * Limit that you can't use named syntax "-" and ":" at the same time,
         * but only the first one used, sometimes it's useful to avoid confusion.
         * @default {false}
         */
        useUniqueNamedSyntaxAtSameTime: false,
        /**
        * This disables the use of longTextTags in the last option
        * receive an boolean or an object with the following properties
        * @default {false}
        */
        disableLongTextTagsInLastOption: {
            /** @default {false} */
            excludeCodeBlocks: false,
        }, 

        /** Use Yuna's choice resolver instead of the default one, put null if you don't want it,
         * 
         * YunaChoiceResolver allows you to search through choices regardless of case or lowercase, 
         * as well as allowing direct use of an choice's value,
         * and not being forced to use only the name. 
         * 
         * @default enabled
         */
        resolveCommandOptionsChoices: {
            /** Allow you to use the value of a choice directly, not necessarily search by name
             * @default {true}
             */
            canUseDirectlyValue: true,
        },

        /** If the first option is of the 'User' type,
         *  it can be taken as the user to whom the message is replying.
         *  @default {null} (not enabled)
         */
        useRepliedUserAsAnOption: {
            /** need to have the mention enabled (@PING)
             * @default {false}
             */
            requirePing: false,
        },

        /**
         *  Allow the use of code block's language as an option
         *
         *  This will always use two options for every code block
         *  The first option is the language (Although it is not specified)
         *  The second option is the code
         *  For this reason, it's not recommended to set this globally
         *  Use it only where needed
         *
         * @default {false}
         */
        useCodeBlockLangAsAnOption: false,
        /**
         * This will cause options with the named syntax to only accept one value instead of all the remaining content.
         * which can be useful with flags at the start.
         * For example:
         * ```sh
         * --named its value
         * ```
         * named option only take "its", and "value" will be taken whichever option is next in the count.
         * @default {false}
         */
        useNamedWithSingleValue: false,
        /**
        * This will cause a longTextTag (`, ", ') to only be initialized if it is NOT preceded by a value.
        * 
        * For example:
        * 
        * ```ts
        * console.log("yes")
        * ```
        * 
        * The above will be parsed only as `console.log("yes")` in a single option.
        * 
        * Otherwise, `console.log(` will be one option and `yes` will be the next. Since the `"` will start a new option.
        * 
        * In other words, with this configuration, to initialize a longTextTag
        * it must be preceded by a space, another longTextTag, or the beginning of the text.
        * 
        * This configuration is enabled by default in `ParserRecommendedConfig.Eval`.
        * 
        * @default {false}
        */
        useNonValueLongTextTagStart: false,
    }
});

// or if you are doing manual installation in your HandleCommand
Yuna.parser({
    // your settings
});
```
### breakSearchOnConsumeAllOptions example

<img src="https://i.imgur.com/duer8NK.png" width="100%" />

### useUniqueNamedSyntaxAtSameTime example

<img src="https://i.imgur.com/myHrl9L.png" width="100%" />

### disableLongTextTagsInLastOption example

<img src="https://i.imgur.com/2BNIBIx.png" width="100%" />

### useRepliedUserAsAnOption

> Suppose we have a command with two options, `user` and `message`. As long as we have the `useRepliedUserAsAnOption` option set, the `user` option will be taken as the user to whom the message is replying, and the other options (if any) will be used normally in the message. In case you are not replying to any message `user` will have to be specified in the message, as it is normally. Example:

**replying example**


<img src="https://i.imgur.com/7aujz0w.png" width="100%" />

**not replying example**


<img src="https://i.imgur.com/llpFwE9.png" width="100%" />

### useNonValueLongTextTagStart

> This option will cause a longTextTag **(`, ", ')** to only be initialized if it is not preceded by a value. For example:

<img src="https://i.imgur.com/gKHoKmO.png" width="100%" />

> Using this option keeps the longTextTag `"` within the same first option without creating a new one. Since the preceding value is a `(`, which is considered a valid value. For the `longTextTag` to create a new option, it must be preceded by a **space**, another **longTextTag**, a **line break**, or **the beginning of the text**.

> If this configuration is not used, then `console.log("yes")` would be split into two options `IF IT ISN'T THE LAST OPTION`, as shown below:

<img src="https://i.imgur.com/3Y3Kbvq.png" width="100%" />

> This configuration is disabled by default, as it could cause unexpected behavior. Therefore, it is manually enabled. However, as shown, it might be more advisable to have it enabled when working with code. For this reason, it has been included in `ParserRecommendedConfig.Eval`.

Also, if necessary, each command can use a specific configuration. For this, you can use the `@DeclareParserConfig` decorator

```js
import { DeclareParserConfig } from "yunaforseyfert";

const options = {
    first: createStringOption({
        description: "first option",
        required: true,
    }),
};

@Declare({
    name: "test",
    description: "with penguins the life is better.",
})
@Options(options)
@DeclareParserConfig({
  // Place your settings here
}) 
export default class TestCommand extends Command {}
```


Also, we provide some recommended configurations `(only one at the moment :] )` for commands such as an Eval.

This can be used as

```js
import { DeclareParserConfig, ParserRecommendedConfig } from "yunaforseyfert";

@DeclareParserConfig(ParserRecommendedConfig.Eval)
```
This will enable **disableLongTextTagsInLastOption** with **excludeCodeBlocks**, **breakSearchOnConsumeAll** and **useNonValueLongTextTagStart**. Things that I consider necessary in an eval.

### CodeBlocks

Of course you can use them!

> *Although for a while we saw them unnecessary with the configuration `ParserRecommendedConfig.Eval` :)*

By default, only the content of the codeblock will be taken, ignoring the language, for example:

<img src="https://i.imgur.com/cscJih1.png" width="100%" />

this will return

```json
{
    "first": "console.log('true')",
}
```

On the other hand, if we use the **useCodeBlockLangAsAnOption** option, the codeblock language will **always** be one option and the code another, i.e. now the codeblock will occupy 2 options, for example, with the same codeblock, you would get:

```json
{
    "first": "js",
    "second": "console.log('true')",
}
```
Although when the language is not specified the "first" option will be left empty, to maintain consistency

<img src="https://i.imgur.com/tGsJAaS.png" width="100%" />

```json
{
    "second": "console.log('true')",
}
```	

### "Flag" options

These are options that can only be used with the named syntax, and are **ignored** from the normal option count. This means that the previous option may be the last one and may take the remaining content. 

They are created by adding the `flag` property as `true` in the option.

For example, suppose we have two options: 

```js
{
    first: createStringOption({
        description: "first option",
        required: true,
    }),
    second: createStringOption({
        description: "second option",
        flag: true,
    }),
}
```

When use:

<img src="https://i.imgur.com/uR4pnXi.png" width="100%" />

Without the flags, first option would always be limited to taking only the first word.

### useNamedWithSingleValue

This will cause the **named options** to only accept **one value** from the one that follows them,
By this I mean that the next word, longTextTag or next codeBlock,
will only be taken, and the rest will follow the normal count of the unnamed (normal) options.

This is most useful with flags options and at startup, because when all normal options have been taken, this property has no effect.

for example:
```sh
--second "second val" content value
```
will return
```json
{
    "first": "content value",
    "second": "second val"
}
```

Another example of the easiest is when you want to achieve the following:

<img src="https://i.imgur.com/7ldqBLz.png" width="100%" />

where --async can be used either at the beginning or at the end.

> Note, async is not taking the codeblock because they are separated by a line break.

🐧
