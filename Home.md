https://web.tarragona.aplicatiuspin.cat/webServices/views/?idOferta=3837&v=ofertes%2FdetallOferta


# M3: Desenvolupament de programari basat en tecnologies orientades a components

### Variables
La paraula reservada per variables es 'let' o 'var'.


#### Exercici:
var Max = 10;
var par= 0, imp = 0;
var texto = "a";
for (var count=0; count<Max; count++) {
  if (count%2 === 0)
  par++;
  else
  imp++;
}
  console.log(par + " parells");
  console.log(imp + " imparells");

#### Exercici:
var Max = 18;
var texto = "a";
for (var count=0; count<Max; count++) {
  console.log(texto);
  texto = texto + "a";
}

#### Exercici: fer l'exercici anterior al revés amb el commandament:

                         texto.slice(0,1);

#### Exercici: ajuntar els dos exercicis anteriors.
var Max = 10;
var texto = "aaaaaaaaaaaaaaaa";
for (var count=0; count<Max; count++) {
  console.log(texto);
  texto=texto.slice(0,-1);
}  
for (var count=0; count<Max; count++) {
  console.log(texto);
  texto = texto + "a";
}

#### Exercici: fer contador que conti al reves i treure ho per consola

### Arrays
process.stdin.resume();
process.stdin.setEncoding('utf8');
// Your code here!
let frutas = ['a', 'b','c'];
frutas.push('d');
//frutas.pop(3);   //El pop elimina el valor de la tercera posició.

console.log(frutas[3]);

console.log(frutas.length);

for (let i=0 ; i<frutas.length ; i++){
    console.log(frutas[i]);
}

#### Exercici: Separar parells i imparells
// Your code here!
let i;
let nums = [6,5,8,9,54,4,5,6,7,12,5,34,34,5,6,7,8,9,4];
let par = [], impar = [];
let max = nums.length;

for (i=0; i<max; i++) {
    
    if (nums[i]%2==0) par.push(nums[i]);
    else impar.push(nums[i]);
}
console.log(par);
console.log(impar);


### Exercici: Dir si es positiu, negatiu o zero.
process.stdin.resume();
process.stdin.setEncoding('utf8');
// Your code here!

let arr = [3,-6,9,7,0,2,-1,5,6];
let max = arr.length;

for (var i=0; i<max ; i++){
    if (arr[i]>0) console.log(arr[i] +" es positiu");
    else if (arr[i]<0) console.log(arr[i] +" es negatiu");
    else console.log(arr[i] +" es zero");
}



### Exercici: Semblant a l'anterior

let arr = [3,-6,9,7,0,2,-1,5,6];
let pos = [];
let neg = [];
let zer = [];
let max = arr.length;

for (var i=0; i<max ; i++){
    if (arr[i]>0) pos.push(arr[i]);
    else if (arr[i]<0) neg.push(arr[i]);
    else zer.push(arr[i]);
}
console.log(pos);
console.log(neg);
console.log(zer);


### Exercici: Descobrir si l'array esta ordenat
process.stdin.resume();
process.stdin.setEncoding('utf8');
// Your code here!

let arr1 = [3,4,5,9,10,12,13,50,60];
let ordenat = 1;
let max = arr1.length-1;

for (var i=1; i<=max ; i++){
    if (arr1[i-1] > arr1[i]){
        ordenat = 0;
        break;
    }

}
if (ordenat) console.log("Esta ordenat");
else console.log("Esta desordenat");

### Serie de fibonacci
Es comença un array de 2 posicions amb el 0 i l'1. I es van sumant i afegint les sumes a la tercera posició, quarta, etc. Es va ampliant l'array inicial de dos posicions.

### Funcions en Javasrcipt
function suma(a,b){
  var total =a+b;
  return total;
}

var resultat = suma(3,5);
console.log(resultat);

### Exercici funcions:
function text(letra,num){    //Els paràmetres es poden inicialitzar a la definicio mateixa de la funció.
    var cadena="";
    for (var i=0; i<num; i++){
        cadena = cadena + letra;
    }
        console.log(cadena);
}

function piramide(letra,veces){
    for (var j=veces; j>0; j--)
    text(letra,j);
}

piramide("c",5);
//text("c",5);

### Calcul IVA

function calcularIva(precio){
    return precio *1.21;
}

function monedaPais(precio, pais){
    if(pais =="Francia")
        return precio + "€";
    else if (pais=="USA")
        return precio + "$";
}

var precioTotal = calcularIva(100);
console.log (monedaPais (precioTotal , "Francia"));

### Calcul nomina

function calculNomina(horas){
    //horas
    var horasNormales = 160;
    var horasExtra = horas - 160;
    
    //sueldo
    var sueldoHoras = horasNormales * 10;
    var sueldoExtra = horasExtra * 15;
    
    //calculo
    var sueldoTotal = sueldoHoras + sueldoExtra;
    
    return sueldoTotal;
}

var nomina = calculNomina(168);
console.log ("Nomina " + nomina + "€");

### Calcul propina
function calcIva(precio){
    return precio * 1.12;
}

function calcProp(precioTotal){
    return precioTotal * 0.05;
}

var total = calcIva(100);
var propina = calcProp(total);
console.log(total);
console.log(propina);


### Array amb randoms

function generaNumRandom(){
    var num = Math.random();
    var num10 = num * 10 + 1;   // Arrodoneix i suma 1, per tenir un rang de 1-10 (i no de l'0 al 9)
    var numRodo = Math.floor(num10);
    return(numRodo);
}

let array = [];

for (i=0; i<10; i++) {
    //array[i] = generaNumRandom();  //Hi ha dues formes d'omplir l'array, aquesta i la següent línia.
    array.push(generaNumRandom());
}

console.log(array);
console.table(array);  //Una altra presentació de resultats

### Aleatori dins un rang

function numIntRandom(min=1,max=10){ //Per defecte (si no passem res, els paràmetres seran 1 i 10.
    return Math.floor(Math.random()*(max-min+1))+min;
}

var numAleat = numIntRandom(7,45);
console.log(numAleat);

### Matrius

var m = [[1,2,3],[4,5,6],[7,8,9]];

function sumMatriu(matriu){
    var suma=0;  //Sempre s'ha de definir el valor inicial, perque sino el compilador no sap si es un integer?
    for (i=0; i<3; i++) {
        for (j=0; j<3; j++){
            suma = suma + matriu[i][j];
        }
    }
    return suma;
}
    console.log(sumMatriu(m));

#### Crear matriu mentres la inicialitzem.

function creaMatriu(){  //Crea matriu i inicialitza a zero.
    var m=[];          //Al principi la matriu es només un array.
    for (i=0; i<4; i++) {
        m[i]=[];    //Es crea un arrai nou en cada fila, i ens queda una matriu.
        for (j=0; j<4; j++){
            m[i][j] = 0;
        }
    }
    return(m);
}
    var matriu = creaMatriu();
    console.table(matriu);

#### Crear matriu i sumar files

function generaNumRandom(){
    var num = Math.random();
    var num10 = num * 10 + 1;   // Arrodoneix i suma 1, per tenir un rang de 1-10 (i no de l'0 al 9)
    var numRodo = Math.floor(num10);
    return(numRodo);
}

function creaMatriu(){  
    var m=[];
    for (i=0; i<4; i++) {
        m[i]=[];    //Es crea un arrai en cada fila.
        for (j=0; j<4; j++){
            if (j==3)
            m[i][j] = 0;
            else
            m[i][j] = generaNumRandom();
        }
    }
    return(m);
}

#### Versió millorada de l'anterior algoritme.

function sumaFiles(m){
    var suma=0;
    for (i=0; i<4; i++) {
        for (j=0; j<4; j++){
            if (j==3){
            m[i][j] = suma; 
            suma=0;
            }
            else
            suma = suma + m[i][j];
        }
    }
    return(suma);
}

    var matriu = creaMatriu();
    sumaFiles(matriu);
    console.table(matriu);

            m[i][j] = suma; 
            suma=0;

