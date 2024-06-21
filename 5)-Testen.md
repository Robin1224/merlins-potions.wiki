In deze sprint heb ik constant getest. Vooral keyboard tests en W3C validation tests heb ik constant uitgevoerd tijdens mijn werkproces.

# Keyboard tests

Tijdens het werken aan dit project heb ik constant keyboard tests uitgevoerd, omdat keyboard accessibility een van de eisen was van onze opdrachtgever. 

Omdat ik met checkboxes en een form element heb gewerkt voor mijn functionaliteit, is vrijwel alles accessible, zonder dat ik daar extra moeite in hoefde te steken. Wel kwam ik er al snel achter dat de focus state op mijn checkboxes niet zichtbaar was, omdat de checkboxes zelf hidden zijn. Daarom heb ik ervoor gekozen om met een `:focus-within` selector een custom focus state te maken voor mijn label elementen, die om de checkbox heen staan. Zo krijgt het ingredient een focus state wanneer de checkbox binnen dit element de focus krijgt.

De code voor deze focus state ziet er als volgt uit:
```css
.ingredient:focus-within, .ingredient:hover{
  outline: none;
  box-shadow: 0 0 0 4px var(--color-focus-ring);
}

.ingredient:focus-within::after, .ingredient:hover::after{
  content:"";
  height: var(--ingredient-size);
  width: var(--ingredient-size);
  border-radius: 0.5rem;
  position: absolute;
  background: rgb(206, 78, 130);
  background: radial-gradient(
    circle,
    var(--color-focus-gradient-inner) 40%,
    var(--color-focus-gradient-outer) 100%
  );
}
```

En dit ziet er als volgt uit:

![image](https://github.com/Robin1224/proof-of-concept-2024/assets/81151231/9ab7b7ea-c3cf-4a60-9843-a6c744ba59de)
![image](https://github.com/Robin1224/proof-of-concept-2024/assets/81151231/6c216a24-43e9-4606-9523-e0317d1cebbb)

# W3C Validator

Ook heb ik tijdens deze sprint de W3C validator meerdere keren gebruikt om te checken of ik mijn HTML goed geschreven heb. Hier resulteerde in principe bijna niks bijzonders uit, maar wel gaf het aan dat ik op een van mijn `<img>` elementen een alt tag vergeten was. 

![image](https://github.com/Robin1224/proof-of-concept-2024/assets/81151231/30ff9252-3ccd-44c4-a8b0-9b3e328dd1c6)

Dit heb ik vervolgens gefixt in mijn code, en hier heb ik als alt tekst de naam gebruikt van de potion die in de foto weergeven wordt.

```html
<img src=<%= potion.asset %> alt=<%= potion.name %>>
```