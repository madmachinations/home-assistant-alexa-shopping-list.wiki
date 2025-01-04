# Alexa Shopping List to Home Assistant Synchroniser

<a href="https://buymeacoffee.com/madmachinations" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/default-orange.png" alt="Buy Me A Coffee" height="41" width="174"></a>

This is a custom component for Home Assistant, which allows you to synchronise your Alexa Shopping List with the Home Assistant shopping list.

**This works even though they cut off third party access to the shopping lists in Summer 2024**

It is made of two main parts:

- **The Server** - This is a small Selenium based application, which accesses your shopping list on the Amazon Website.
- **The Component** - This is the part you add to your Home Assistant installation. It connects to the server to periodically sync the shopping lists in both places