# Atividade-das-10-quest-es-javascript

----------------Questão 1----------------

let idade = prompt("Por favor, digite a sua idade:");

if (Number(idade) >= 18) {
    console.log("Você é maior de idade");
} else {
    console.log("Você é menor de idade");
}

--------------questão 2-----------------

let numero = prompt("Digite um numero par ou impar:" );

if (numero % 2 === 0) {
    console.log("numero par");
} else {
    console.log("numero impar");
}

------------------questão 3----------------


let numero1 = Number(prompt("Digite o primeiro numero: "));
let numero2 = Number(prompt("Digite o segundo numero: "));

console.log("1 - Soma");
console.log("2 - Subtração");
console.log("3 - Multiplicação");
console.log("4 - Divisão");


let escolha = prompt("Escolha o tipo de operaçao: ");


if (escolha === "1") {
    console.log(numero1 + numero2);
} else if (escolha === "2") {
    console.log(numero1 - numero2);
} else if (escolha === "3") {
    console.log(numero1 * numero2);
} else if (escolha === "4") {
    console.log(numero1 / numero2);
} else {
    console.log("Opçao errada");
}

------------------questão 4-------------------


let numero = Number(prompt("Digite um numero para eu mostrar a tabuada: "));

console.log(numero * 1);
console.log(numero * 2);
console.log(numero * 3);
console.log(numero * 4);
console.log(numero * 5);
console.log(numero * 6);
console.log(numero * 7);
console.log(numero * 8);
console.log(numero * 9);
console.log(numero * 10);

--------------------questão 5-----------------


let nota1 = Number(prompt("Primeira nota do aluno: "));
let nota2 = Number(prompt("segunda nota do aluno: "));
let nota3 = Number(prompt("terceira nota do aluno: "));

let soma = nota1 + nota2 + nota3

let media = soma / 3

console.log("A media do aluno foi: " + media)

-----------------questão 6----------------

let numero = parseInt(prompt("Digite um numero positivo e inteiro:"));

if (numero > 0) {
    for (let i = 1; i <= numero; i++) {
        console.log(i);
    }
} else {
    console.log("Por favor, digita um numero positivo e inteiro, >:(.");
}


---------------------questão 7---------------

let soma = 0;
let numero = parseInt(prompt("digite um numero (digite 0 para parar):"));

while (numero !== 0) {
    soma += numero;
    numero = parseInt(prompt("digite outro numero (digite 0 para parar):"));
}

console.log("A soma total é: " + soma);

--------------------questão 8---------------

let positivos = 0;

for (let i = 1; i <= 5; i++) {
    let numero = parseFloat(prompt("digite o " + i + " número:"));

    if (numero > 0) {
        positivos++;
    }
}

console.log("A quantidade de numeros positivos é: " + positivos);

-------------------questão 9------------------

let senhaCorreta = "1234";

let tentativasMaximas = 3

let acessoLiberado = false;

for(let  i  = 1;  i<= tentativasMaximas; i++){
    let tentativa = "1234";
    
    if(tentativa = senhaCorreta){
        console.log("acesso permitido");
        acessoLiberado = true
        break;
    }else{
        console.log("senha incorreta")
    }
}

if(!acessoLiberado){
    console.log("Suas tentativas acabaram")
}

-------------------------------questão 10-------------------

let numero = parseInt(prompt("digite um numero inteiro positivo:"));
let fatorial = 1;

if (numero >= 0) {

for (let i = 1; i <= numero; i++) {
     fatorial *= i;
}

console.log("O fatorial de " + numero + " é: " + fatorial);

} else {
    console.log("digite um numero inteiro positivo!");
}


