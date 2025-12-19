# RPG Narrativo em C# – PSI9

## 🎮 Ordem Paranormal – Versão Educativa (Consola)

Este projeto é um **RPG narrativo em C# (modo consola)**, criado para fins educativos.
O jogo inspira-se em histórias de mistério e investigação paranormal.

Cada aluno irá **acrescentar uma parte da história**, aplicando conceitos básicos de programação.

---

## 🎯 Objetivos do Projeto

Com este projeto vais aprender a:
- Trabalhar com **C# em modo consola**
- Usar:
  - `Console.WriteLine()`
  - `Console.ReadLine()`
  - `if / else`
  - `switch`
  - métodos
  - classes simples
- Ler e compreender código existente
- Trabalhar com **GitHub** (clone, commit, push)
- Participar num **projeto colaborativo**

---

## 🧑‍🎓 O que cada aluno deve fazer

Cada aluno deve:

1. Criar **UMA cena nova** para o jogo
2. Criar **UM ficheiro `.cs`**
3. A cena deve:
   - Ter texto narrativo
   - Ter pelo menos **1 escolha**
   - Alterar o estado do jogador (vida, sanidade ou conhecimento)

---

## 📁 Estrutura do Projeto

RPG-Ordem-Paranormal/
│
├── Program.cs
├── Player.cs
│
├── Story/
│ ├── CenaInicial.cs
│ ├── (A tua cena aqui- deve conter o nome do aluno).cs
│
└── README.md


📌 **Todas as cenas devem ficar dentro da pasta `Story`**

---

## ✍️ Regras importantes

✅ Podes usar:
- `Console.WriteLine()`
- `Console.ReadLine()`
- `if / else`
- `switch`
- métodos
- classes simples

❌ NÃO podes usar:
- ciclos infinitos (`while(true)`)
- listas, arrays ou bases de dados
- bibliotecas externas
- código copiado da internet sem explicação

📌 Mantém o código **simples e bem comentado**.

---

## 🧩 Exemplo de Cena

```csharp
static class FlorestaSombria
{
    public static void Executar(Player p)
    {
        Console.WriteLine("Entraste numa floresta silenciosa...");
        Console.WriteLine("1 - Avançar");
        Console.WriteLine("2 - Voltar atrás");

        string op = Console.ReadLine();

        if (op == "1")
        {
            Console.WriteLine("Ouves um sussurro estranho.");
            p.Sanidade -= 10;
        }
        else
        {
            Console.WriteLine("Decides recuar.");
        }

        p.Estado();
    }
}
