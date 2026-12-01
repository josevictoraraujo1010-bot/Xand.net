# Xand.net
Programa {
	
inteiro opcao
cadeia nomes[40]
real nota1[40],nota2[40]
inteiro quantidade=0

funcao cadastrar() {
	
se(quantidade<40){
escreva("Digite nome do aluno: ")
leia(nomes[quantidade])
escreva("aluno cadastrado com sucesso!\n")
quantidade++
escreva("Aluno cadastrado com sucesso!")
} 
senao{
	escreva("limite de alunos atingidos!\n")
}
}
funcao menu() {
faca{
escreva("\n#Olá! Seja Bem-Vindo ao Sistema Escolar Raio de Sol\n")
escreva("----------------------------------------------\n")
escreva("1-Cadastrar aluno(s)\n")
escreva("2-Cadastrar nota(s)\n")
escreva("3-Listar turma\n")
escreva("4-Consultar média individual\n")
escreva("5-Consultar média geral\n")
escreva("6-Buscar aluno\n")
escreva("7-Sair\n")
escreva("----------------------------------------------\n")
escreva("Escolha uma opção: ")
leia(opcao)
escolha(opcao){
	caso 1:
	cadastrar()
	pare
	
caso 2:
se(quantidade==0){
escreva("Nenhum aluno cadastrado!\n")
}
senao{
inteiro aluno
escreva("Digite o número do aluno:\n")
para(inteiro i=0;i<quantidade;i++){
escreva(i+1," - ",nomes[i],"\n")
}
leia(aluno)
se(aluno>=1 e aluno<=quantidade){
escreva("Digite a primeira nota (0 a 10): ")
leia(nota1[aluno-1])
se(nota1[aluno-1]<0 ou nota1[aluno-1]>10){
escreva("Nota inválida!\n")
}
senao{
escreva("Digite a segunda nota (0 a 10): ")
leia(nota2[aluno-1])
se(nota2[aluno-1]<0 ou nota2[aluno-1]>10){
	escreva("Nota inválida!\n")
}
senao{
escreva("Notas cadastradas com sucesso!\n")
}
}
}
senao{
escreva("Aluno inválido!\n")
}
}
pare
caso 3:
escreva("\nLista de alunos cadastrados:\n")
se(quantidade==0){
escreva("Nenhum aluno cadastrado!\n")
}
senao{
para(inteiro i=0;i<quantidade;i++){
escreva(i+1," - ",nomes[i],"\n")
}
}
pare
caso 4:
se(quantidade==0){
escreva("Nenhum aluno cadastrado!\n")
}
senao{
inteiro aluno
real media
escreva("Digite o número do aluno:\n")
para(inteiro i=0;i<quantidade;i++){
escreva(i+1," - ",nomes[i],"\n")
}
leia(aluno)
se(aluno>=1 e aluno<=quantidade){
media=(nota1[aluno-1]+nota2[aluno-1])/2
escreva("Aluno: ",nomes[aluno-1],"\n")
escreva("Média individual: ",media,"\n")
}
senao{
escreva("Aluno inválido!\n")
}
}
pare
caso 5:
se(quantidade==0){
escreva("Nenhum aluno cadastrado!\n")
}
senao{
real soma=0,mediaGeral
para(inteiro i=0;i<quantidade;i++){
soma=soma+(nota1[i]+nota2[i])/2
}
mediaGeral=soma/quantidade
escreva("Média geral da turma: ",mediaGeral,"\n")
}
pare
caso 6:
se(quantidade==0){
escreva("Nenhum aluno cadastrado!\n")
}
senao{
cadeia busca
logico encontrado=falso
escreva("Digite o nome do aluno: ")
leia(busca)
para(inteiro i=0;i<quantidade;i++){
se(nomes[i]==busca){
escreva("Aluno encontrado: ",nomes[i],"\n")
encontrado=verdadeiro
}
}
se(encontrado==falso){
escreva("Aluno não encontrado!\n")
}
}
pare
caso 7:
escreva("Saindo do Sistema Escolar Raio de Sol...\n")
pare
caso contrario:
escreva("Opção inválida!\n")
}
}enquanto(opcao!=7)
}
funcao inicio() {
menu()
}
}