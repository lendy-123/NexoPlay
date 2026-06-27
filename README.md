# NexoPlay

### Código CSS original: 

```
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:Arial, Helvetica, sans-serif;
    background:#141414;
    color:white;

}

header{
    background:#1d1d1d;
    padding:20px 40px;
    display:flex;
    justify-content:space-between;
    align-items:center;
    border-bottom:3px solid #00d9ff;

}

header h1{
    color:#00d9ff;

}

nav ul{
    display:flex;
    list-style:none;
    gap:25px;

}

nav a{
    color:white;
    text-decoration:none;
    font-weight:bold;

}

nav a:hover{
    color:#00d9ff;

}

.contenedor{
    display:grid;
    grid-template-columns:240px 1fr;
    min-height:calc(100vh - 120px);

}

aside{
    background:#1f1f1f;
    padding:25px;

}

aside h2{
    margin-bottom:20px;
    color:#00d9ff;

}

aside ul{
    list-style:none;

}

aside li{
    padding:12px 0;
    border-bottom:1px solid #333;

}

main{
    padding:25px;

}

.videos{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
    gap:30px;

}

.card{
    background:#252525;
    border-radius:15px;
    overflow:hidden;
    display:flex;
    flex-direction:column;
    justify-content:space-between;
    align-items:center;
    padding:25px;
    box-shadow:0 4px 12px rgba(0,0,0,.4);
    transition:.3s;

}

.card:hover{
    transform:translateY(-8px);

}

.card img{
    width:100%;
    border-radius:10px;
    margin-bottom:20px;

}

.card h3{
    text-align:center;
    margin-bottom:18px;
    font-size:1.6rem;

}

.card button{
    background:#00d9ff;
    color:black;
    border:none;
    padding:12px 25px;
    border-radius:8px;
    cursor:pointer;
    font-weight:bold;

}

.card button:hover{
    background:white;

}

footer{
    background:#1d1d1d;
    text-align:center;
    padding:18px;
    margin-top:20px;

}

@media(max-width:768px){
    .contenedor{
        grid-template-columns:1fr;

    }

    header{
        flex-direction:column;
        gap:20px;

    }

    nav ul{
        flex-direction:column;
        align-items:center;

    }

    aside{
        text-align:center;

    }

}
```
### Prompt enviado 
Analiza ese codigo de boton que te acabo de dar tu como programador senior deberas optimizar ese código, genera colores con contraste accesible (AAA) y añade variables CSS. Todo con el fin de que sean mejores opciones para mi pagina web de eSports.

### CSS devuelto
```
/* ===========================
   Variables globales
=========================== */

:root{
    --color-primary:#00E5FF;
    --color-primary-hover:#00C8E0;
    --color-primary-active:#00ACC1;

    --color-text:#081018;
    --color-text-light:#F8FAFC;

    --radius:12px;

    --shadow:
        0 8px 20px rgba(0,229,255,.25);

    --transition:.25s ease;
}


/* ===========================
   Botón
=========================== */

.card button{

    background:var(--color-primary);

    color:var(--color-text);

    border:none;

    padding:14px 28px;

    border-radius:var(--radius);

    font-size:16px;

    font-weight:700;

    letter-spacing:.5px;

    cursor:pointer;

    transition:
        background var(--transition),
        transform var(--transition),
        box-shadow var(--transition);

    box-shadow:var(--shadow);
}


/* Hover */

.card button:hover{

    background:var(--color-primary-hover);

    transform:translateY(-2px);

}


/* Click */

.card button:active{

    background:var(--color-primary-active);

    transform:translateY(1px);

}


/* Accesibilidad */

.card button:focus-visible{

    outline:3px solid white;

    outline-offset:3px;

}
```
### Preguntas 

Considero que el código obtenido si respeta el diseño responsivo ya que no utiliza medidas fijas que puedan romper la distribución de la interfaz. Asi como que algunas de las ventajas que brinda son:

1. Genera una mayor legibilidad.
2. Que al momento de que el usuario interactúe con la pagina automaticamente tenga mini respuestas visuales que mejoran la experiencia y la accesibilidad.
3.Según su naturaleza al momento de hacer una modificación solo se cambia una variable en especifico en lugar de cada color en todo el archivo. 