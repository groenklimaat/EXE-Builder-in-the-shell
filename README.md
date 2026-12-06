# EXE-Builder-in-the-shell
"Is an exe builder from the shell"
# 1. Check en installeer Python 3.13 (als het nog niet bestaat)
if (!(Get-Command python -ErrorAction SilentlyContinue)) {
    Write-Host "Python installeren..." -ForegroundColor Yellow
    winget install --id Python.Python.3.13 --accept-package-agreements --accept-source-agreements --scope user
    $env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")
}

# 2. Installeer PyInstaller
Write-Host "PyInstaller installeren..." -ForegroundColor Yellow
python -m pip install --upgrade pip
python -m pip install pyinstaller

# 3. Maak de map en het bestand aan
$map = "$HOME\Documents\ExeBuilder"
mkdir $map -Force | Out-Null
Set-Location $map

$script = @'
import tkinter as tk
from tkinter import ttk, filedialog, messagebox, scrolledtext
import subprocess, sys, os, threading
from datetime import datetime

class PyToExeBuilder:
    def __init__(self, root):
        self.root = root
        self.root.title("Py -> EXE Builder v1.0")
        self.root.geometry("900x700")
        self.root.configure(bg='#0a0a1a')
        self.script_path = tk.StringVar()
        self.exe_name = tk.StringVar()
        self.onefile = tk.BooleanVar(value=True)
        self.windowed = tk.BooleanVar(value=True)
        self.clean = tk.BooleanVar(value=True)
        self.is_building = False
        self._setup_ui()
        self._log("Welkom bij de EXE Wizard!", 'success')

    def _setup_ui(self):
        main = tk.Frame(self.root, bg='#0a0a1a')
        main.pack(fill=tk.BOTH, expand=True, padx=20, pady=15)
        hdr = tk.Frame(main, bg='#0a0a1a')
        hdr.pack(fill=tk.X, pady=(0, 15))
        tk.Label(hdr, text="PY -> EXE BUILDER", font=('Segoe UI', 24, 'bold'), bg='#0a0a1a', fg='#00d4ff').pack(side=tk.LEFT)
       
        cfg = tk.Frame(main, bg='#141a2e')
        cfg.pack(fill=tk.X, pady=(0, 15), ipady=15, ipadx=15)
       
        row1 = tk.Frame(cfg, bg='#141a2e')
        row1.pack(fill=tk.X, pady=(0, 10))
        tk.Label(row1, text="Script (.py):", font=('Segoe UI', 11, 'bold'), bg='#141a2e', fg='#fff', width=15, anchor='w').pack(side=tk.LEFT)
        tk.Entry(row1, textvariable=self.script_path, font=('Segoe UI', 10), bg='#1a2240', fg='#fff', relief='flat').pack(side=tk.LEFT, fill=tk.X, expand=True, padx=(0, 8), ipady=6)
        tk.Button(row1, text="Kies", font=('Segoe UI', 10, 'bold'), bg='#2a2a4a', fg='#00d4ff', relief='flat', command=self._browse_script).pack(side=tk.LEFT)

        row2 = tk.Frame(cfg, bg='#141a2e')
        row2.pack(fill=tk.X, pady=(0, 10))
        tk.Label(row2, text="EXE naam:", font=('Segoe UI', 11, 'bold'), bg='#141a2e', fg='#fff', width=15, anchor='w').pack(side=tk.LEFT)
        tk.Entry(row2, textvariable=self.exe_name, font=('Segoe UI', 10), bg='#1a2240', fg='#fff', relief='flat').pack(side=tk.LEFT, fill=tk.X, expand=True, padx=(0, 8), ipady=6)

        row3 = tk.Frame(cfg, bg='#141a2e')
        row3.pack(fill=tk.X, pady=(5, 0))
        tk.Label(row3, text="Opties:", font=('Segoe UI', 11, 'bold'), bg='#141a2e', fg='#fff', width=15, anchor='w').pack(side=tk.LEFT)
        for text, var in [("1 bestand", self.onefile), ("Geen console", self.windowed), ("Schone build", self.clean)]:
            tk.Checkbutton(row3, text=text, variable=var, bg='#141a2e', fg='#fff', selectcolor='#141a2e').pack(side=tk.LEFT, padx=(0, 20))

        btn_row = tk.Frame(main, bg='#0a0a1a')
        btn_row.pack(fill=tk.X, pady=(0, 15))
        self.build_btn = tk.Button(btn_row, text="BOUW EXE", font=('Segoe UI', 14, 'bold'), bg='#2ed573', fg='#0a0a1a', relief='flat', command=self._start_build)
        self.build_btn.pack(side=tk.LEFT, padx=(0, 10))
        self.open_btn = tk.Button(btn_row, text="Open dist map", font=('Segoe UI', 12, 'bold'), bg='#2a2a4a', fg='#00d4ff', relief='flat', command=self._open_dist, state='disabled')
        self.open_btn.pack(side=tk.LEFT)

        self.progress = ttk.Progressbar(main, mode='indeterminate')
        self.progress.pack(fill=tk.X, pady=(0, 10))

        self.log_text = scrolledtext.ScrolledText(main, font=('Consolas', 9), bg='#0a0e1a', fg='#aabbcc', relief='flat')
        self.log_text.pack(fill=tk.BOTH, expand=True)
        for tag, color in [('success', '#2ed573'), ('error', '#ff4757'), ('info', '#00d4ff')]:
            self.log_text.tag_configure(tag, foreground=color)

    def _browse_script(self):
        f = filedialog.askopenfilename(filetypes=[("Python files", "*.py")])
        if f:
            self.script_path.set(f)
            self.exe_name.set(os.path.splitext(os.path.basename(f))[0])

    def _open_dist(self):
        d = os.path.join(os.path.dirname(self.script_path.get()), "dist")
        if os.path.exists(d): os.startfile(d)

    def _start_build(self):
        if self.is_building: return
        script = self.script_path.get()
        name = self.exe_name.get()
        if not script or not os.path.exists(script) or not name: return
        self.is_building = True
        self.build_btn.config(state='disabled', text='BEZIG...')
        self.progress.start(10)
        threading.Thread(target=self._build_thread, args=(script, name), daemon=True).start()

    def _build_thread(self, script, name):
        try:
            self._log("Build start...", 'info')
            cmd = [sys.executable, "-m", "PyInstaller"]
            if self.onefile.get(): cmd.append("--onefile")
            if self.windowed.get(): cmd.append("--windowed")
            if self.clean.get(): cmd.append("--clean")
            cmd.extend(["--name", name, os.path.abspath(script)])
           
            process = subprocess.Popen(cmd, cwd=os.path.dirname(os.path.abspath(script)), stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True)
            for line in iter(process.stdout.readline, ''):
                if line: self._log(line.strip()[:100], 'info')
            process.wait()
            if process.returncode == 0:
                self._log("SUCCES! EXE is klaar.", 'success')
                self.root.after(0, lambda: self.open_btn.config(state='normal'))
            else:
                self._log("MISLUKT.", 'error')
        except Exception as e:
            self._log(f"Fout: {e}", 'error')
        finally:
            self.is_building = False
            self.progress.stop()
            self.root.after(0, lambda: self.build_btn.config(state='normal', text='BOUW EXE'))

    def _log(self, msg, tag='info'):
        def do():
            self.log_text.insert(tk.END, f"{msg}\n", tag)
            self.log_text.see(tk.END)
        self.root.after(0, do)

if __name__ == "__main__":
    root = tk.Tk()
    app = PyToExeBuilder(root)
    root.mainloop()
'@

# 4. Schrijf het bestand en start de GUI

Stap 2 new terminal

# 1. Check en installeer Python 3.13 (als het nog niet bestaat)
if (!(Get-Command python -ErrorAction SilentlyContinue)) {
    Write-Host "Python installeren..." -ForegroundColor Yellow
    winget install --id Python.Python.3.13 --accept-package-agreements --accept-source-agreements --scope user
    $env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")
}

# 2. Installeer PyInstaller
Write-Host "PyInstaller installeren..." -ForegroundColor Yellow
python -m pip install --upgrade pip
python -m pip install pyinstaller

# 3. Maak de map en het bestand aan
$map = "$HOME\Documents\ExeBuilder"
mkdir $map -Force | Out-Null
Set-Location $map

$script = @'
import tkinter as tk
from tkinter import ttk, filedialog, messagebox, scrolledtext
import subprocess, sys, os, threading
from datetime import datetime

class PyToExeBuilder:
    def __init__(self, root):
        self.root = root
        self.root.title("Py -> EXE Builder v1.0")
        self.root.geometry("900x700")
        self.root.configure(bg='#0a0a1a')
        self.script_path = tk.StringVar()
        self.exe_name = tk.StringVar()
        self.onefile = tk.BooleanVar(value=True)
        self.windowed = tk.BooleanVar(value=True)
        self.clean = tk.BooleanVar(value=True)
        self.is_building = False
        self._setup_ui()
        self._log("Welkom bij de EXE Wizard!", 'success')

    def _setup_ui(self):
        main = tk.Frame(self.root, bg='#0a0a1a')
        main.pack(fill=tk.BOTH, expand=True, padx=20, pady=15)
        hdr = tk.Frame(main, bg='#0a0a1a')
        hdr.pack(fill=tk.X, pady=(0, 15))
        tk.Label(hdr, text="PY -> EXE BUILDER", font=('Segoe UI', 24, 'bold'), bg='#0a0a1a', fg='#00d4ff').pack(side=tk.LEFT)
       
        cfg = tk.Frame(main, bg='#141a2e')
        cfg.pack(fill=tk.X, pady=(0, 15), ipady=15, ipadx=15)
       
        row1 = tk.Frame(cfg, bg='#141a2e')
        row1.pack(fill=tk.X, pady=(0, 10))
        tk.Label(row1, text="Script (.py):", font=('Segoe UI', 11, 'bold'), bg='#141a2e', fg='#fff', width=15, anchor='w').pack(side=tk.LEFT)
        tk.Entry(row1, textvariable=self.script_path, font=('Segoe UI', 10), bg='#1a2240', fg='#fff', relief='flat').pack(side=tk.LEFT, fill=tk.X, expand=True, padx=(0, 8), ipady=6)
        tk.Button(row1, text="Kies", font=('Segoe UI', 10, 'bold'), bg='#2a2a4a', fg='#00d4ff', relief='flat', command=self._browse_script).pack(side=tk.LEFT)

        row2 = tk.Frame(cfg, bg='#141a2e')
        row2.pack(fill=tk.X, pady=(0, 10))
        tk.Label(row2, text="EXE naam:", font=('Segoe UI', 11, 'bold'), bg='#141a2e', fg='#fff', width=15, anchor='w').pack(side=tk.LEFT)
        tk.Entry(row2, textvariable=self.exe_name, font=('Segoe UI', 10), bg='#1a2240', fg='#fff', relief='flat').pack(side=tk.LEFT, fill=tk.X, expand=True, padx=(0, 8), ipady=6)

        row3 = tk.Frame(cfg, bg='#141a2e')
        row3.pack(fill=tk.X, pady=(5, 0))
        tk.Label(row3, text="Opties:", font=('Segoe UI', 11, 'bold'), bg='#141a2e', fg='#fff', width=15, anchor='w').pack(side=tk.LEFT)
        for text, var in [("1 bestand", self.onefile), ("Geen console", self.windowed), ("Schone build", self.clean)]:
            tk.Checkbutton(row3, text=text, variable=var, bg='#141a2e', fg='#fff', selectcolor='#141a2e').pack(side=tk.LEFT, padx=(0, 20))

        btn_row = tk.Frame(main, bg='#0a0a1a')
        btn_row.pack(fill=tk.X, pady=(0, 15))
        self.build_btn = tk.Button(btn_row, text="BOUW EXE", font=('Segoe UI', 14, 'bold'), bg='#2ed573', fg='#0a0a1a', relief='flat', command=self._start_build)
        self.build_btn.pack(side=tk.LEFT, padx=(0, 10))
        self.open_btn = tk.Button(btn_row, text="Open dist map", font=('Segoe UI', 12, 'bold'), bg='#2a2a4a', fg='#00d4ff', relief='flat', command=self._open_dist, state='disabled')
        self.open_btn.pack(side=tk.LEFT)

        self.progress = ttk.Progressbar(main, mode='indeterminate')
        self.progress.pack(fill=tk.X, pady=(0, 10))

        self.log_text = scrolledtext.ScrolledText(main, font=('Consolas', 9), bg='#0a0e1a', fg='#aabbcc', relief='flat')
        self.log_text.pack(fill=tk.BOTH, expand=True)
        for tag, color in [('success', '#2ed573'), ('error', '#ff4757'), ('info', '#00d4ff')]:
            self.log_text.tag_configure(tag, foreground=color)

    def _browse_script(self):
        f = filedialog.askopenfilename(filetypes=[("Python files", "*.py")])
        if f:
            self.script_path.set(f)
            self.exe_name.set(os.path.splitext(os.path.basename(f))[0])

    def _open_dist(self):
        d = os.path.join(os.path.dirname(self.script_path.get()), "dist")
        if os.path.exists(d): os.startfile(d)

    def _start_build(self):
        if self.is_building: return
        script = self.script_path.get()
        name = self.exe_name.get()
        if not script or not os.path.exists(script) or not name: return
        self.is_building = True
        self.build_btn.config(state='disabled', text='BEZIG...')
        self.progress.start(10)
        threading.Thread(target=self._build_thread, args=(script, name), daemon=True).start()

    def _build_thread(self, script, name):
        try:
            self._log("Build start...", 'info')
            cmd = [sys.executable, "-m", "PyInstaller"]
            if self.onefile.get(): cmd.append("--onefile")
            if self.windowed.get(): cmd.append("--windowed")
            if self.clean.get(): cmd.append("--clean")
            cmd.extend(["--name", name, os.path.abspath(script)])
           
            process = subprocess.Popen(cmd, cwd=os.path.dirname(os.path.abspath(script)), stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True)
            for line in iter(process.stdout.readline, ''):
                if line: self._log(line.strip()[:100], 'info')
            process.wait()
            if process.returncode == 0:
                self._log("SUCCES! EXE is klaar.", 'success')
                self.root.after(0, lambda: self.open_btn.config(state='normal'))
            else:
                self._log("MISLUKT.", 'error')
        except Exception as e:
            self._log(f"Fout: {e}", 'error')
        finally:
            self.is_building = False
            self.progress.stop()
            self.root.after(0, lambda: self.build_btn.config(state='normal', text='BOUW EXE'))

    def _log(self, msg, tag='info'):
        def do():
            self.log_text.insert(tk.END, f"{msg}\n", tag)
            self.log_text.see(tk.END)
        self.root.after(0, do)

if __name__ == "__main__":
    root = tk.Tk()
    app = PyToExeBuilder(root)
    root.mainloop()
'@

# 4. Schrijf het bestand en start de GUI
[System.IO.File]::WriteAllText("$map\build_exe.py", $script, [System.Text.UTF8Encoding]::new($false))
Write-Host "Klaar! De EXE Wizard wordt nu geopend..." -ForegroundColor Green
python "$map\build_exe.py"



Stap2


# 1. Check en installeer Python 3.13 (als het nog niet bestaat)
if (!(Get-Command python -ErrorAction SilentlyContinue)) {
    Write-Host "Python installeren..." -ForegroundColor Yellow
    winget install --id Python.Python.3.13 --accept-package-agreements --accept-source-agreements --scope user
    $env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")
}

# 2. Installeer PyInstaller
Write-Host "PyInstaller installeren..." -ForegroundColor Yellow
python -m pip install --upgrade pip
python -m pip install pyinstaller

# 3. Maak de map en het bestand aan
$map = "$HOME\Documents\ExeBuilder"
mkdir $map -Force | Out-Null
Set-Location $map

$script = @'
import tkinter as tk
from tkinter import ttk, filedialog, messagebox, scrolledtext
import subprocess, sys, os, threading
from datetime import datetime

class PyToExeBuilder:
    def __init__(self, root):
        self.root = root
        self.root.title("Py -> EXE Builder v1.0")
        self.root.geometry("900x700")
        self.root.configure(bg='#0a0a1a')
        self.script_path = tk.StringVar()
        self.exe_name = tk.StringVar()
        self.onefile = tk.BooleanVar(value=True)
        self.windowed = tk.BooleanVar(value=True)
        self.clean = tk.BooleanVar(value=True)
        self.is_building = False
        self._setup_ui()
        self._log("Welkom bij de EXE Wizard!", 'success')

    def _setup_ui(self):
        main = tk.Frame(self.root, bg='#0a0a1a')
        main.pack(fill=tk.BOTH, expand=True, padx=20, pady=15)
        hdr = tk.Frame(main, bg='#0a0a1a')
        hdr.pack(fill=tk.X, pady=(0, 15))
        tk.Label(hdr, text="PY -> EXE BUILDER", font=('Segoe UI', 24, 'bold'), bg='#0a0a1a', fg='#00d4ff').pack(side=tk.LEFT)
       
        cfg = tk.Frame(main, bg='#141a2e')
        cfg.pack(fill=tk.X, pady=(0, 15), ipady=15, ipadx=15)
       
        row1 = tk.Frame(cfg, bg='#141a2e')
        row1.pack(fill=tk.X, pady=(0, 10))
        tk.Label(row1, text="Script (.py):", font=('Segoe UI', 11, 'bold'), bg='#141a2e', fg='#fff', width=15, anchor='w').pack(side=tk.LEFT)
        tk.Entry(row1, textvariable=self.script_path, font=('Segoe UI', 10), bg='#1a2240', fg='#fff', relief='flat').pack(side=tk.LEFT, fill=tk.X, expand=True, padx=(0, 8), ipady=6)
        tk.Button(row1, text="Kies", font=('Segoe UI', 10, 'bold'), bg='#2a2a4a', fg='#00d4ff', relief='flat', command=self._browse_script).pack(side=tk.LEFT)

        row2 = tk.Frame(cfg, bg='#141a2e')
        row2.pack(fill=tk.X, pady=(0, 10))
        tk.Label(row2, text="EXE naam:", font=('Segoe UI', 11, 'bold'), bg='#141a2e', fg='#fff', width=15, anchor='w').pack(side=tk.LEFT)
        tk.Entry(row2, textvariable=self.exe_name, font=('Segoe UI', 10), bg='#1a2240', fg='#fff', relief='flat').pack(side=tk.LEFT, fill=tk.X, expand=True, padx=(0, 8), ipady=6)

        row3 = tk.Frame(cfg, bg='#141a2e')
        row3.pack(fill=tk.X, pady=(5, 0))
        tk.Label(row3, text="Opties:", font=('Segoe UI', 11, 'bold'), bg='#141a2e', fg='#fff', width=15, anchor='w').pack(side=tk.LEFT)
        for text, var in [("1 bestand", self.onefile), ("Geen console", self.windowed), ("Schone build", self.clean)]:
            tk.Checkbutton(row3, text=text, variable=var, bg='#141a2e', fg='#fff', selectcolor='#141a2e').pack(side=tk.LEFT, padx=(0, 20))

        btn_row = tk.Frame(main, bg='#0a0a1a')
        btn_row.pack(fill=tk.X, pady=(0, 15))
        self.build_btn = tk.Button(btn_row, text="BOUW EXE", font=('Segoe UI', 14, 'bold'), bg='#2ed573', fg='#0a0a1a', relief='flat', command=self._start_build)
        self.build_btn.pack(side=tk.LEFT, padx=(0, 10))
        self.open_btn = tk.Button(btn_row, text="Open dist map", font=('Segoe UI', 12, 'bold'), bg='#2a2a4a', fg='#00d4ff', relief='flat', command=self._open_dist, state='disabled')
        self.open_btn.pack(side=tk.LEFT)

        self.progress = ttk.Progressbar(main, mode='indeterminate')
        self.progress.pack(fill=tk.X, pady=(0, 10))

        self.log_text = scrolledtext.ScrolledText(main, font=('Consolas', 9), bg='#0a0e1a', fg='#aabbcc', relief='flat')
        self.log_text.pack(fill=tk.BOTH, expand=True)
        for tag, color in [('success', '#2ed573'), ('error', '#ff4757'), ('info', '#00d4ff')]:
            self.log_text.tag_configure(tag, foreground=color)

    def _browse_script(self):
        f = filedialog.askopenfilename(filetypes=[("Python files", "*.py")])
        if f:
            self.script_path.set(f)
            self.exe_name.set(os.path.splitext(os.path.basename(f))[0])

    def _open_dist(self):
        d = os.path.join(os.path.dirname(self.script_path.get()), "dist")
        if os.path.exists(d): os.startfile(d)

    def _start_build(self):
        if self.is_building: return
        script = self.script_path.get()
        name = self.exe_name.get()
        if not script or not os.path.exists(script) or not name: return
        self.is_building = True
        self.build_btn.config(state='disabled', text='BEZIG...')
        self.progress.start(10)
        threading.Thread(target=self._build_thread, args=(script, name), daemon=True).start()

    def _build_thread(self, script, name):
        try:
            self._log("Build start...", 'info')
            cmd = [sys.executable, "-m", "PyInstaller"]
            if self.onefile.get(): cmd.append("--onefile")
            if self.windowed.get(): cmd.append("--windowed")
            if self.clean.get(): cmd.append("--clean")
            cmd.extend(["--name", name, os.path.abspath(script)])
           
            process = subprocess.Popen(cmd, cwd=os.path.dirname(os.path.abspath(script)), stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True)
            for line in iter(process.stdout.readline, ''):
                if line: self._log(line.strip()[:100], 'info')
            process.wait()
            if process.returncode == 0:
                self._log("SUCCES! EXE is klaar.", 'success')
                self.root.after(0, lambda: self.open_btn.config(state='normal'))
            else:
                self._log("MISLUKT.", 'error')
        except Exception as e:
            self._log(f"Fout: {e}", 'error')
        finally:
            self.is_building = False
            self.progress.stop()
            self.root.after(0, lambda: self.build_btn.config(state='normal', text='BOUW EXE'))

    def _log(self, msg, tag='info'):
        def do():
            self.log_text.insert(tk.END, f"{msg}\n", tag)
            self.log_text.see(tk.END)
        self.root.after(0, do)

if __name__ == "__main__":
    root = tk.Tk()
    app = PyToExeBuilder(root)
    root.mainloop()
'@

