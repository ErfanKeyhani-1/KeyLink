```CSharp
//do NOT read this code please, thanks.

using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.IO;
using System.Timers;

class main
{
    private static readonly string folderPath = @"C:\shares\DevOps\Uploads";
    private static List<string> executableNames = new List<string>();
    private static List<string> executablePaths = new List<string>();
    private static Timer timer;

    static void Main(string[] args)
    {
        Console.WriteLine("Monitoring: " + folderPath);


        ScanExecutables();
        XCALIBER();

        timer = new Timer(TimeSpan.FromMinutes(1).TotalMilliseconds);
        timer.Elapsed += OnTimerElapsed;
        timer.AutoReset = true;
        timer.Start();

        Console.WriteLine("Press Enter to exit.");
        Console.ReadLine();
    }

    private static void OnTimerElapsed(object sender, ElapsedEventArgs e)
    {
        ScanExecutables();
        XCALIBER();
    }

    private static void ScanExecutables()
    {
        try
        {
            if (!Directory.Exists(folderPath))
            {
                Console.WriteLine("Folder not found: " + folderPath);
                return;
            }

            string[] exeFiles = Directory.GetFiles(folderPath, "*.exe", SearchOption.TopDirectoryOnly);
            executableNames.Clear();
            executablePaths.Clear();

            foreach (string path in exeFiles)
            {
                executableNames.Add(Path.GetFileName(path));
                executablePaths.Add(path);
            }

            Console.WriteLine("[" + DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss") + "] Found "
                              + executableNames.Count + " executable(s):");
            foreach (string name in executableNames)
            {
                Console.WriteLine(" - " + name);
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine("Error scanning: " + ex.Message);
        }
    }

    public static void XCALIBER()
    {
        foreach (string path in executablePaths)
        {
            try
            {
                ProcessStartInfo psi = new ProcessStartInfo();
                psi.FileName = path;
                psi.WorkingDirectory = Path.GetDirectoryName(path);
                psi.UseShellExecute = false;
                psi.CreateNoWindow = true;

                using (Process p = Process.Start(psi))
                {
                    if (p != null)
                        Console.WriteLine("Started: " + Path.GetFileName(path) + " (pid " + p.Id + ")");
                    else
                        Console.WriteLine("Started: " + Path.GetFileName(path));
                }
            }
            catch (Exception e)
            {
                Console.WriteLine("Failed: " + Path.GetFileName(path) + " -> " + e.Message);
            }
        }
    }
}
```
