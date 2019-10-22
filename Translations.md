# Translations

Translations for each language are set in json files in
[src/translations](https://github.com/DigixGlobal/governance-ui-components/tree/develop/src/translations).
When adding new text for one language, please provide the same key for all other
languages so that it compiles correctly.

You can supply the same English translation for all the languages and Digix will
take care of updating the correct translation for each respective language.

### Formatting

You can use `markdown` in the json files if you need to add simple formatting.
If you want to inject variables, enclose the word in double curly braces `{{}}`.
For0 example:
```
The {{fruit}} is **{{color}}**
```

will render as "The apple is **red**" when you provide the values for `fruit`
(apple) and `color` (red).

### Usage

Compile the translations using the following script:

```bash
npm run ui:generate-translations
```

The translations are already being passed to the props, so you can access them
directly via `this.props.translations`. See
PR [#209](https://github.com/DigixGlobal/governance-ui-components/pull/209/files)
for an example of how it's implemented in the DAO.

The translations will be displayed as plain text. To render translations that
use markdown formatting to html, use
[react-markdown](https://github.com/rexxars/react-markdown).

```javascript
import Markdown from 'react-markdown';

render () {
  const { foo } = this.props.translations;
  return <Markdown source={foo} escapeHtml={false} />;
}
```

For injecting variables into  translations, you can use the `injectTranslation`
helper like so:

```javascript
import { injectTranslation } from '@digix/gov-ui/utils/helpers';

const translation = "The {{fruit}} is {{color}}.";
const injected = injectTranslation(translation, {
  fruit: 'apple',
  color: 'red',
});

console.log(injected); // "The apple is red."
```

You can also add `data-digix` attributes with `injectTranslation`. See PR
[#214](https://github.com/DigixGlobal/governance-ui-components/pull/214) for
more information. Also note that using `injectTranslation` will automatically
return a `<ReactMarkdown/>` component, so there's no need to worry about
rendering it to html.