Het bouwen hebben wij gedaan met node js, ik heb html, css en js gebruikt om een nieuw kaartje te maken. Ik heb gebruikt gemaakt van nieuwe technieken die ik niet eerder heb gebruikt.

Ik heb een marquee gemaakt in mijn kaartje:


```html
<div class="marquee">
 <span>Tim Oosterveer - 25-09-1999 - Student - front-end-developer</span>
 <span>Tim Oosterveer - 25-09-1999 - Student - front-end-developer</span>
 <span>Tim Oosterveer - 25-09-1999 - Student - front-end-developer</span>
 <span>Tim Oosterveer - 25-09-1999 - Student - front-end-developer</span>
</div>
```

```css
.marquee {
  color: var(--background-color-two);
  display: inline-block;
  animation: to-the-left 30s linear infinite;
  text-align: center;
  white-space: nowrap;
  padding-left: 100%;
  margin-top: 5%;
}

.marquee span {
  font-size: 2em;
  font-weight: bold;
  padding-left: 2rem;
}

@keyframes to-the-left {
  100% {
    transform: translate(-100%, 0);
  }
}
```

De card flip heb ik gemaakt met javascript en een svg waar je op kan klikken.

```js
let card = document.querySelector(".card");
let svg = document.querySelector("#button");

svg.addEventListener("click", toggle);

function toggle() {
  card.classList.toggle("back");
}
```

Er komt ook data uit de api wat ik heb gebruikt in mijn visitekaartje, dit is naam, avatar en bio.

```html
    <div class="back">
      <img src="<%=member.avatar%>" alt="" />
      <article><%=member.html%></article>
      <div class="bio_open">
        <div class="bio">
          <p><%=member.bio.html%></p>
        </div>
      </div>
    </div>
```