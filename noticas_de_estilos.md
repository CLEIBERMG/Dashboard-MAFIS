/\*
\*{
margin: 0;
padding: 0;
text-decoration: none;
font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
}

header {
display: flex;
height: 5rem;
width: 100%;
position: fixed;
top: 0;
left: 250px;
background-color:aliceblue;
align-items: center;
justify-content: start;
border: 2px solid gray;

}
.e-c {
display: flex;
background-color: rgba(0, 239, 0, 0.312);
align-items: center;
justify-content: center;
border-radius: 5px;
border: 1.5px solid rgb(3, 163, 3);
margin: 20px;
height: 60px;
width: 140px;
color: green;
gap: 5px;

}

.e-c-2 {
display: flex;
justify-content: center;
flex-direction: column;
}
.e-c-3 {
justify-content: center;
color: rgba(60, 60, 60, 0.918);
}
.b-a {
display: flex;
justify-content: start;
align-items: center;
gap: 10px;
height: 50px;
width: 40%;
}
.b-c {
cursor: pointer;
background-color: aliceblue;
border: none;
display: flex;
justify-content: center;
align-items: center;
gap: 5px;

}
.b-c {
background-color: aliceblue;
border-radius: 4px;
height: 30px;
width: 110px;
border: 1.5px solid gray;
display: flex;
align-items: center;
justify-content: start;
gap: 5px;
border: none;
cursor: pointer;

}
/\*

body {
background-color: rgba(220, 20, 60, 0.439);
}

aside {
width: 250px;
height: 100%;
position: fixed;
background-color: aliceblue;
top: 0;
left: 0;

}

figure {
height: 5rem;
width: auto;
color: white;
align-items: center;
background: linear-gradient(135deg, #00A357, #0066CC);
display: flex;
justify-content: start;
gap: 10px;
}

img {
display: block;
margin-left: 8px;
background-color: white;
border-radius: 50%;

}
/\*

main {
display: flex;
flex-direction: column;
height: 100%;
width: 100%;
background-color: rgba(255, 255, 255, 0.811);
align-items: center;
justify-content: center;
position: fixed;
left: 250px;
top: 82px;
border: 2px solid rgba(128, 128, 128, 0.794);

}

.pc1 {
display: flex;
background-color: white;
position: absolute;
left: 200px;
top: 100px;
border-radius: 10px;
border: #0066CC solid 1px;
justify-items: center;
justify-content: center;
height: 200px;
width: 800px;

}

.pc1-1 {
display: flex;
justify-content: center;
align-items: center;

}

.pc1-2 {
background-color: #0066cc91;
display: flex;
justify-content: center;
align-items: center;
height: 100px;
bottom: 0;
}
\*/

/\*

main {
max-width: 1100px;
margin: 32px auto;
padding: 20px;
display: grid;
gap: 22px;
grid-template-columns: 1fr;
}

/_ -------------------------
Sección superior: saludo y acciones
------------------------- _/
/\*
.top-panel {
display: flex;
flex-direction: column;
gap: 14px;
}

.top-row {
display: flex;
justify-content: space-between;
align-items: center;
gap: 12px;
}

.welcome {
background: linear-gradient(180deg, rgba(255,255,255,0.6), rgba(255,255,255,0.5));
padding: 18px 22px;
border-radius: 12px;
box-shadow: 0 8px 18px rgba(15,23,36,0.04);
display: flex;
justify-content: space-between;
align-items: center;
width: 100%;
gap: 12px;
}

.welcome-left h2 {
margin: 0;
font-size: 20px;
font-weight: 700;
color: #0b1220;
}
.welcome-left span {
display: block;
margin-top: 6px;
color: #6b7280;
font-size: 13px;
}

.welcome-right {
display: flex;
align-items: center;
gap: 12px;
}

.status-dot {
display: inline-flex;
align-items: center;
gap: 8px;
color: #0f1724;
font-size: 14px;
color: #0b1220;
}
/_
.status-dot::before{
content: "";
width: 10px;
height: 10px;
border-radius: 50%;
background: #34d399; /_ green - online
display: inline-block;
box-shadow: 0 0 0 4px rgba(52,211,153,0.08);
}
_/
/_
.btn-report {
background: #2563eb;
color: #fff;
border: none;
padding: 9px 14px;
border-radius: 8px;
font-weight: 600;
cursor: pointer;
box-shadow: 0 6px 18px rgba(37,99,235,0.12);
}
.btn-report:hover { transform: translateY(-2px); }

/\* -------------------------

    Period selector
    ------------------------- *

.period-row {
display: flex;
align-items: center;
gap: 10px;
padding: 10px 16px;
color: #374151;
font-size: 14px;
border-radius: 10px;
background: white;
box-shadow: 0 8px 18px rgba(15,23,36,0.03);
width: fit-content;
}

.period-row span { margin-right: 6px; color:#6b7280; font-weight:600; }

.period-row .period-btn {
background: transparent;
border: 1px solid transparent;
padding: 8px 12px;
border-radius: 8px;
cursor: pointer;
font-weight:600;
color: #374151;
}
.period-row .period-btn.active {
background: #2563eb;
color: #fff;
box-shadow: 0 6px 18px rgba(37,99,235,0.12);
border: none;
}
\*/
/_ ===============================
HEADER
================================ _/
/\*

header {
grid-column: 2 / 3;
background: #fff;
padding: 0 25px;
display: flex;
align-items: center;
justify-content: space-between;
box-shadow: 0 2px 8px rgba(0,0,0,.08);

}
\*/
/_ ===============================
SIDEBAR
================================ _/
/_
aside {
background-color:#d1fae5;
padding: 10px;
color: white;
}
_/

/_ ===============================
MAIN
================================ _/
/_
main {
grid-column: 2 / 3;
padding: 30px;
}
_/

/_ ===============================
TÍTULO ESTADO GENERAL
================================ _/

/_ ===============================
CONTENEDOR INDICADORES
================================ _/
/_
main > div:nth-child(3) {
background: white;
border-radius: 18px;
padding: 25px;
background-color: black;
}
_/

/_
/_ GRID TARJETAS
main > div:nth-child(3) {
display: grid;
grid-template-columns: repeat(4, 1fr);
gap: 20px;
background-color: #1fa971;
}
\*/

/_ CADA TARJETA
main > div:nth-child(3) > div:not(:first-child) {
background: #f9fafc;
padding: 20px;
border-radius: 16px;
background-color: #1976ff;
}
_/

/\*========LO VOY A NECESITAR
main > div:nth-child(3) b {
font-size: 14px;
}

main > div:nth-child(3) span {
display: block;
margin-top: 10px;
font-size: 22px;
font-weight: bold;
}

main > div:nth-child(3) small {
display: block;
color: #666;
margin-top: 5px;
}

/_ COLORES DE ESTADO
main > div:nth-child(3) span:last-child {
margin-top: 10px;
font-size: 13px;
padding: 4px 10px;
border-radius: 20px;
background: #d1fae5;
color: #065f46;
width: fit-content;
}
_/

/* ===============================
FOOTER INDICADORES
================================
main footer {
grid-column: 1 / -1;
text-align: center;
margin-top: 20px;
font-size: 13px;
color: #666;
}
*LO VOY A NECESITARRR/
