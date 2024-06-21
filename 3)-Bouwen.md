# Routes

In mijn project zijn maar 4 routes. 3 GET routes, en 1 POST route.

Wanneer de index pagina geladen wordt, moet het alle ingrediënten, en alle potions tonen. Daarom moet ik twee verschillende requests uitvoeren wanneer iemand deze route bezoekt.

Dit heb ik aangepakt met een `Promise.all` object, en de data van deze fetches voeg ik vervolgens samen tot 1 data object. Dit ziet er in mijn code als volgt uit:

```js
// Maak een GET route voor de index pagina
app.get("/", function (request, response) {
  // Voer tegelijkertijd een GET request uit naar de API om de ingredienten, en de potions op de halen
  Promise.all([
    fetch("https://potion-api-jet.vercel.app/ingredients"),
    fetch("https://potion-api-jet.vercel.app/potions"),
  ])
    .then(function (responses) {
      // Maak van beide responses een json object
      return Promise.all(
        responses.map(function (response) {
          return response.json();
        })
      );
    })
    .then(function (data) {
      // Maak een leeg object aan om de data te combineren
      let finalData = {};

      // Voeg de data objecten toe aan het finalData object
      finalData.ingredients = data[0];
      finalData.potions = data[1];

      // Render de index.ejs template en geef de gecombineerde data mee
      response.render("index", { data: finalData });
    })
    .catch(function (error) {
      // Als er een error is met de fetches, dan wordt deze hier opgevangen
      console.error("Error:", error);
    });
});
```

De andere GET routes zijn heel simpel. De POST route heeft wel wat logica. Ik zet alle ingrediënten die meegegeven worden (deze worden meegegeven als ID) om van een string tot een number, omdat de data zo verwacht wordt door de API. Vervolgens test ik de response die ik terugkrijg. Wanneer ik een recept meegeef dat geen potion maakt, krijg ik een response van `undefined`, dus render ik dan de `/failed` route. Anders render ik de `/result` route met het ID van de potion in de URL.

Deze route ziet er in de code als volgt uit:

```js
app.post("/brew", function (request, response) {
  const convertedBody = request.body.ingredients.map(Number);

  fetch("https://potion-api-jet.vercel.app/brew", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      ingredients: convertedBody,
    }),
  }).then((data) => {
    data.json().then((data) => {

      if (data.id === undefined) {
        response.redirect(`/failed`);
        return;
      }
      
      response.redirect(`/result/${data.id}`);
    });
  });
});
```

# Recipe book

In de main HTML pagina staat een recepten boek. Dit heb ik gemaakt door alle pagina's in een container te zetten, maar alleen 1 pagina tegelijk te renderen, door alle andere pagina's een `display: none;` property te geven. Onderaan het boek staan twee navigatieknoppen die ik met Javascript de functionaliteit heb gegeven om tussen de pagina's te kunnen wisselen.

De code voor het boek ziet er als volgt uit:

```html
<div class="book" data-current="0">
  <% data.potions?.forEach(potion => { %> 
  <%- include('partials/potionPage', {potion: potion, ingredients: data.ingredients}) %> 
  <% }) %>
  <div class="book-navigation">
    <button class="previous-page" disabled type="button"><</button>
    <button class="next-page" type="button">></button>
  </div>
  <button class="close-book" type="button"><</button>
</div>
```

Het potionPage component rendert de verschillende pagina's, en zorgt ervoor dat eerst alleen de eerste pagina zichtbaar is, door de rest van de pagina's een `display: none;` utility class te geven:

```html
<div class="potion-page <%= (potion.id == 0 ? "" : "display-none") %>" data-id=<%= potion.id %>>
  <div class="potion-title" style="background-color: <%= potion.color.rgba %>;">
    <img src=<%= potion.asset %> alt=<%= potion.name %> width="200" height="200">
    <div>
      <h2><%= potion.name %></h2>
      <p><%= potion.description %></p>
    </div>
  </div>
  <div class="potion-effects">
    <h3>Effects</h3>
    <ul>
    <% potion.effects.forEach(effect => { %>
      <li><%= effect %></li>
    <% }) %>
    </ul>
  </div>
  <div class="potion-recipe">
    <% potion.ingredients.forEach(ingredientID => { %> 
    <%- include('recipeIngredientCard', {ingredient: ingredients[ingredientID]}) %> 
    <% }) %>
    <div class="empty-slot"></div>
    <div class="empty-slot"></div>
    <div class="empty-slot"></div>
    <div class="empty-slot"></div>
    <div class="empty-slot"></div>
    <div class="empty-slot"></div>
  </div>
</div>
```

In de client side Javascript heb ik er vervolgens voor gezorgd dat de knoppen onderaan het boek tussen de pagina's flippen. Dit heb ik met de volgende code gedaan:

```js
document.querySelector(".previous-page").addEventListener("click", function () {
  const currentPage = document.querySelector(".book").dataset.current;
  const newPage = parseInt(currentPage) - 1;
  const lastPage = document.querySelectorAll(".potion-page").length - 1;

  document.querySelector(".book").dataset.current = newPage;
  document.querySelectorAll(".potion-page").forEach((el) => {
    if (el.dataset.id == newPage) {
      el.classList.remove("display-none");
    } else {
      el.classList.add("display-none");
    };
  });

  checkButtonsDisabled(newPage, lastPage);
});

document.querySelector(".next-page").addEventListener("click", function () {
  const currentPage = document.querySelector(".book").dataset.current;
  const newPage = parseInt(currentPage) + 1;
  const lastPage = document.querySelectorAll(".potion-page").length - 1;

  document.querySelector(".book").dataset.current = newPage;
  document.querySelectorAll(".potion-page").forEach((el) => {
    if (el.dataset.id == newPage) {
      el.classList.remove("display-none");
    } else {
    el.classList.add("display-none");
    };
  });

  checkButtonsDisabled(newPage, lastPage);
});

function checkButtonsDisabled (newPage, lastPage) {
  if (newPage == lastPage) {
    document.querySelector(".next-page").disabled = true;
  } else {
    document.querySelector(".next-page").disabled = false;
  };

  if (newPage == 0) {
    document.querySelector(".previous-page").disabled = true;
  } else {
    document.querySelector(".previous-page").disabled = false;
  };
}
```

Deze code checkt eerst wat de index van de huidige pagina is, wat de index van de pagina is waar je naartoe navigeert en wat het totale aantal pagina's is.

Daarna loopt het door alle pagina's in het boek, en haalt het de `display-none` class weg van de pagina waar je naartoe navigeert, en zorgt het ervoor dat alle andere pagina's deze wel hebben.

Ten slotte voert het de `checkButtonsDisabled` function uit, wat ervoor zorgt dat de terug knop disabled is wanneer je op de eerste pagina bent, en dat de volgende knop disabled is wanneer je op de laatste pagina bent.

# Active ingredients

In het midden van de pagina is een active ingredients grid. Wanneer een gebruiker een ingrediënt aanklikt, wordt het in de cauldron gestopt en komt het in het midden van het scherm tevoorschijn. Dit geeft meer duidelijkheid aan de gebruiker over welke ingrediënten actief zijn. Om progressive enhancement te proberen toe te passen heb ik ervoor gekozen om deze elementen een label element te maken die gelinkt staat aan de checkboxes onderin de pagina. Dit betekende echter wel dat deze elementen beiden in hetzelfde form element moesten staan, en dus heb ik uiteindelijk mijn hele pagina in een form element moeten zetten om mijn layout te kunnen behouden.

De code voor deze grid ziet er als volgt uit:

```html
<div class="ingredients-active">
  <div class="active-grid">
    <% data.ingredients.forEach(ingredient => { %> 
    <%- include('partials/activeIngredientCard', {ingredient: ingredient}) %> 
    <% }) %>
    <div class="empty-slot"></div>
    <div class="empty-slot"></div>
    <div class="empty-slot"></div>
    <div class="empty-slot"></div>
    <div class="empty-slot"></div>
    <div class="empty-slot"></div>
  </div>
  <button type="submit">Brew Potion</button>
</div>
```

Er staat via CSS een max width en height op de container, en een `overflow: hidden` property, waardoor de empty slots niet meer zichtbaar worden als er een ingredient toegevoegd wordt. Dit ziet er dan uiteindelijk zo uit:

![image](https://github.com/Robin1224/proof-of-concept-2024/assets/81151231/d829019f-5152-4f39-9f32-98811562c1f8)
![image](https://github.com/Robin1224/proof-of-concept-2024/assets/81151231/f0923873-d6ec-473b-9143-d89fc00c5097)
![image](https://github.com/Robin1224/proof-of-concept-2024/assets/81151231/7939de54-f8f7-47d4-93ef-c7a57038181b)

De `activeIngredientCard` elementen zien er als volgt uit, en zijn gewoon label elementen die gelinkt zijn aan de bijbehorende checkboxes met een `for` attribuut.

```html
<label for="input<%= ingredient.id %>" class="ingredient display-none">
  <img src="<%= ingredient.asset %>" alt="<%= ingredient.name %>" height="100" width="100" />
  <!-- <%= ingredient.id %> -->
</label>
```

Met client side javascript zorg ik er vervolgens voor dat deze labels verborgen en getoond worden wanneer de checkboxes gecheckt zijn. Dit doe ik met eventListeners op de checkboxes:

```js
document
  .querySelectorAll(".ingredients-list input[type=checkbox]")
  .forEach((el) => {
    el.addEventListener("change", function () {

      if (this.checked) {
        document.querySelector(`.active-grid label[for="${this.id}"]`).classList.remove("display-none")
      } else {
        document.querySelector(`.active-grid label[for="${this.id}"]`).classList.add("display-none")
      };
```

# Custom focus & active state

Via CSS heb ik een custom focus state toegevoegd op mijn elementen. Ik kwam er al snel achter dat de checkboxes geen zichtbare focus state hebben, omdat deze verborgen zijn. Om ervoor te zorgen dat de focus wel zichtbaar werd, heb ik een custom focus state gemaakt voor op het label dat om de checkbox heen staat. Dit heb ik in de CSS gemaakt door middel van de `:focus-within` selector. De code hiervoor ziet er als volgt uit:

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

En het resultaat is als volgt:

![image](https://github.com/Robin1224/proof-of-concept-2024/assets/81151231/3f61a35d-f339-412a-897e-4e61543a932d)
![image](https://github.com/Robin1224/proof-of-concept-2024/assets/81151231/9ab7b7ea-c3cf-4a60-9843-a6c744ba59de)
![image](https://github.com/Robin1224/proof-of-concept-2024/assets/81151231/6c216a24-43e9-4606-9523-e0317d1cebbb)

Ditzelfde concept heb ik ook toegepast om een custom active state te maken voor de checkboxes. Dit heb ik als volgt toegepast:

```css
.ingredient:has(input:checked) {
  outline: none;
  box-shadow: 0 0 0 4px var(--color-selected-ring);
}

.ingredient:has(input:checked)::after{
  content:"";
  height: var(--ingredient-size);
  width: var(--ingredient-size);
  border-radius: 0.5rem;
  position: absolute;
  background: rgb(206, 78, 130);
  background: radial-gradient(
    circle,
    var(--color-selected-gradient-inner) 40%,
    var(--color-selected-gradient-outer) 100%
  );
}
```

En dit ziet er uiteindelijk zo uit op mijn pagina:
![image](https://github.com/Robin1224/proof-of-concept-2024/assets/81151231/9e661ec2-c26a-4d5d-994e-59e88428adb1)

# Performance

Helaas waren alle image assets alleen in PNG formaat, en kon onze opdrachtgever deze niet in een ander formaat leveren. Image optimisation was daarom niet echt mogelijk. Wel heb ik op ieder image element een width en height attribuut toegevoegd, en heb ik lazy loading toegepast waar dit relevant was, zoals bijvoorbeeld in de ingredientCard components.

```html
<img src="<%= ingredient.asset %>" alt="<%= ingredient.name %>" loading="lazy" height="100" width="100"/>
```