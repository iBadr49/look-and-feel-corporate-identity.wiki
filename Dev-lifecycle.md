# Dev-lifecycle
## Analyse
Ik en mijn Vinimini groep hebben we naar de huidige Vinimini website gekeken wat voor soort (font, kleuren, logo, buttons ..) ze hebben gebruikt.

## Ontwerpen
We hebben in Miro alle component die wij hebben gebruikt gezet, zie voorbeeld hieronder:

![image](https://user-images.githubusercontent.com/112857932/206447305-4e2a68be-8e2c-4000-ab75-8778ea9f6b56.png) <br>

Daarna hebben samen we 1 huisstijl gekozen.

## Bouwen
Ik moest mijn (Buttons, font, formulieren etc) veranderen naar onze huisstijl die we gekozen hebben.

### Buttons
Ik heb mijn Buttons veranderd naar onze styleguide. kijk hieronder:

![image](https://user-images.githubusercontent.com/112857932/206451695-b1344040-a0b6-40a1-b00e-af078a96fcaf.png)

_Stukje code:_ <br>

```css

.btn::before{
    content: "";
    position: absolute;
    background-color: #72afa6;
    left: 0;
    top: 0;
    width: 100%;
    height: 100%; 
    border-radius: 27.5px;   
    z-index: -1;
}

.btn{
    font-family: var(--font);
    background: none;
    border-radius: 27.5px;
    text-transform: uppercase;
    padding: 15px 30px;
    min-width: 200px;
    margin: 10px;
    cursor: pointer;
    transition: color 0.4s linear; 
    position: relative; 
    display: block;
    text-decoration: none;
    font-size: 15px;
    color: #72afa6;
  }

  .btn:hover{
      color:  #fff;
  
  }

```

### Font
Ik heb mijn font voor mijn website aangepast zie hieronder:

![image](https://user-images.githubusercontent.com/112857932/206454524-e0305088-2f07-4240-b91e-4210ad5047d9.png)

_Stukje code:_ <br>

```
@import url('https://fonts.googleapis.com/css2
family=Montserrat:wght@200;300;400;600;700&display=swap');

```
### Kleuren

Ik heb mijn ook gehouden aan de kleuren van de huidige website.
Ik probeer ook mijn code kort te houden door var zie voorbeeld hieronder: 

```
:root {
--font: 'Montserrat';
--geel: #f4eb34;
--groen: #72A7A5;
}
```
Ik heb de _var_ nog niet helemaal gebruikt in mijn eigen code maar dat ga ik nog doen.

### Formulieren
Ik heb een _input_ tekst gebruikt maar hij is nog niet helemaal compleet. Zie hieronder: <br>

![image](https://user-images.githubusercontent.com/112857932/206485520-4f902ea9-4f56-495a-adf4-293ab82c9d35.png)

## Integreren
Ik moet nog wat meer aanpassingen doen, dat ga ik de aankomende dagen aan werken maar voor nu heb ik dit gedaan (WEBSITE URL) https://ibadr49.github.io/all-human-accessible-website/ 

## Testen
Mijn Website in online te zien op mijn Github-Pagina. 