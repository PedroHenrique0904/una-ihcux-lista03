# una-ihcux-lista03

using System;
using System.Threading;

class Program
{
    static void Main()
    {
        Console.WriteLine("Iniciando scanner do sistema...\n");

        for (int i = 0; i <= 100; i += 10)
        {
            Console.WriteLine($"Verificando arquivos... {i}%");
            Thread.Sleep(500); // pausa de meio segundo
        }

        Console.WriteLine("\nAnalisando ameaças...");
        Thread.Sleep(1000);

        Console.WriteLine("Nenhuma ameaça encontrada!");
        Thread.Sleep(500);

        Console.WriteLine("\nFinalizando...");
        Thread.Sleep(500);

        Console.WriteLine("Scanner concluído com sucesso!");
    }
}
