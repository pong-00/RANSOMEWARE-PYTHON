# file: advanced_screen_lock.py
import tkinter as tk
from tkinter import messagebox
import random
import string
import sys
import os
import subprocess
import winreg
import getpass
import ctypes
import time
from datetime import datetime
import threading
import hashlib
import psutil
import win32api
import win32con
import win32process
import win32gui
import win32security
from Crypto.Cipher import AES
from Crypto.Util.Padding import pad, unpad
import base64
import sqlite3
import json
from typing import Optional

# ========== CẤU HÌNH ==========
LOCK_ID_FILE = "C:\\Windows\\System32\\lock_id.dat"
LOCK_KEY_FILE = "C:\\Windows\\System32\\lock_key.dat"
LOG_FILE = "C:\\Windows\\System32\\lock_log.dat"
DB_FILE = "C:\\Windows\\System32\\lock_db.dat"
REGISTRY_KEY = r"Software\Microsoft\Windows\CurrentVersion\Run"
APP_NAME = "WindowsSecurityCore"

class AdvancedScreenLock:
    def __init__(self):
        self.root = tk.Tk()
        self.session_id = self.generate_session_id()
        self.failed_attempts = 0
        self.max_attempts = 5
        self.lock_until = 0
        self.setup_window()
        self.lock_id = self.get_or_create_lock_id()
        self.aes_key = self.get_or_create_aes_key()
        self.setup_system_lock()
        self.create_database()
        self.log_event("SYSTEM_LOCK_STARTED", self.lock_id)
        
    def setup_window(self):
        """Cấu hình cửa sổ khóa với bảo vệ nâng cao"""
        self.root.title("Windows Security Core - SYSTEM LOCKED")
        self.root.configure(bg='#0a0a0a')
        
        screen_width = self.root.winfo_screenwidth()
        screen_height = self.root.winfo_screenheight()
        
        # Cấu hình window không thể đóng
        self.root.overrideredirect(True)
        self.root.geometry(f"{screen_width}x{screen_height}+0+0")
        self.root.attributes('-topmost', True)
        self.root.protocol("WM_DELETE_WINDOW", self.prevent_close)
        
        # Chặn tất cả phím tắt
        self.block_all_shortcuts()
        
        # Chạy thread bảo vệ
        self.protection_thread = threading.Thread(target=self.window_protector, daemon=True)
        self.protection_thread.start()
        
        self.create_advanced_ui()
    
    def block_all_shortcuts(self):
        """Chặn tất cả phím tắt hệ thống"""
        shortcuts = [
            "<Alt-F4>", "<Control-Alt-Delete>", "<Control-Escape>",
            "<Alt-Tab>", "<Windows_L>", "<Windows_R>",
            "<Control-Shift-Escape>", "<Alt-F1>", "<Alt-F2>",
            "<Control-w>", "<Control-q>", "<Escape>"
        ]
        
        for shortcut in shortcuts:
            self.root.bind(shortcut, lambda e: "break")
        
        # Chặn chuột phải
        self.root.bind("<Button-3>", lambda e: "break")
    
    def window_protector(self):
        """Bảo vệ cửa sổ liên tục"""
        while True:
            try:
                # Luôn đưa lên trên cùng
                self.root.attributes('-topmost', True)
                
                # Ngăn minimize/maximize/close
                hwnd = self.get_window_handle()
                if hwnd:
                    # Vô hiệu hóa nút close
                    style = win32gui.GetWindowLong(hwnd, win32con.GWL_STYLE)
                    style &= ~win32con.WS_SYSMENU
                    win32gui.SetWindowLong(hwnd, win32con.GWL_STYLE, style)
                    
                    # Khóa kích thước
                    win32gui.SetWindowPos(
                        hwnd, win32con.HWND_TOPMOST,
                        0, 0, 0, 0,
                        win32con.SWP_NOMOVE | win32con.SWP_NOSIZE |
                        win32con.SWP_NOZORDER | win32con.SWP_FRAMECHANGED
                    )
                
                # Kiểm tra nếu window bị mất focus
                if not self.root.focus_get():
                    self.root.focus_force()
                    self.root.grab_set_global()
                
            except Exception as e:
                self.log_event("WINDOW_PROTECTION_ERROR", str(e))
            
            time.sleep(0.5)
    
    def get_window_handle(self):
        """Lấy handle của window"""
        try:
            return win32gui.FindWindow(None, "Windows Security Core - SYSTEM LOCKED")
        except:
            return None
    
    def create_advanced_ui(self):
        """Tạo giao diện nâng cao"""
        # Background gradient
        bg_frame = tk.Frame(self.root, bg='#0a0a0a')
        bg_frame.pack(fill=tk.BOTH, expand=True)
        
        # Header
        header = tk.Frame(bg_frame, bg='#1a1a1a', height=80)
        header.pack(fill=tk.X, side=tk.TOP)
        
        tk.Label(
            header,
            text="🔒 WINDOWS SECURITY CORE",
            font=("Segoe UI", 24, "bold"),
            fg="#ff4444",
            bg='#1a1a1a'
        ).pack(pady=20)
        
        # Main content
        main_content = tk.Frame(bg_frame, bg='#0a0a0a')
        main_content.pack(expand=True, pady=50)
        
        # Warning
        warning_frame = tk.Frame(main_content, bg='#0a0a0a')
        warning_frame.pack(pady=20)
        
        tk.Label(
            warning_frame,
            text="⚠️ CRITICAL SYSTEM LOCK ⚠️",
            font=("Segoe UI", 32, "bold"),
            fg="#ff4444",
            bg='#0a0a0a'
        ).pack()
        
        tk.Label(
            warning_frame,
            text="Unauthorized access detected. System locked for security.",
            font=("Segoe UI", 14),
            fg="#cccccc",
            bg='#0a0a0a'
        ).pack(pady=10)
        
        # ID Display với hiệu ứng
        id_frame = tk.Frame(main_content, bg='#1a1a1a', relief=tk.RAISED, borderwidth=2)
        id_frame.pack(pady=30, padx=50, fill=tk.X)
        
        tk.Label(
            id_frame,
            text="SYSTEM IDENTIFICATION CODE",
            font=("Consolas", 12),
            fg="#888888",
            bg='#1a1a1a'
        ).pack(pady=(10, 0))
        
        self.id_label = tk.Label(
            id_frame,
            text=self.lock_id,
            font=("Consolas", 28, "bold"),
            fg="#00ff88",
            bg='#1a1a1a'
        )
        self.id_label.pack(pady=(0, 10))
        
        # Input section
        input_frame = tk.Frame(main_content, bg='#0a0a0a')
        input_frame.pack(pady=30)
        
        tk.Label(
            input_frame,
            text="Enter decryption key provided by administrator:",
            font=("Segoe UI", 14),
            fg="#ffffff",
            bg='#0a0a0a'
        ).pack(pady=10)
        
        # Key input với style hiện đại
        entry_frame = tk.Frame(input_frame, bg='#2a2a2a', relief=tk.SUNKEN, borderwidth=1)
        entry_frame.pack()
        
        self.key_entry = tk.Entry(
            entry_frame,
            font=("Consolas", 20),
            width=30,
            show="•",
            bg='#1a1a1a',
            fg='#ffffff',
            insertbackground='white',
            relief=tk.FLAT,
            justify='center'
        )
        self.key_entry.pack(padx=10, pady=10)
        self.key_entry.focus()
        
        # Bind Enter key
        self.key_entry.bind('<Return>', lambda e: self.check_key())
        
        # Attempts counter
        self.attempts_label = tk.Label(
            input_frame,
            text=f"Attempts remaining: {self.max_attempts - self.failed_attempts}",
            font=("Segoe UI", 11),
            fg="#ffaa44",
            bg='#0a0a0a'
        )
        self.attempts_label.pack(pady=5)
        
        # Unlock button
        unlock_btn = tk.Button(
            input_frame,
            text="🔓 UNLOCK SYSTEM",
            font=("Segoe UI", 14, "bold"),
            bg="#007acc",
            fg="white",
            activebackground="#005a99",
            activeforeground="white",
            command=self.check_key,
            width=20,
            height=2,
            relief=tk.FLAT,
            cursor="hand2"
        )
        unlock_btn.pack(pady=20)
        
        # Footer với thông tin
        footer = tk.Frame(bg_frame, bg='#1a1a1a', height=60)
        footer.pack(fill=tk.X, side=tk.BOTTOM)
        
        self.time_label = tk.Label(
            footer,
            text="",
            font=("Segoe UI", 10),
            fg="#888888",
            bg='#1a1a1a'
        )
        self.time_label.pack(pady=10)
        
        tk.Label(
            footer,
            text=f"Session: {self.session_id} | All activities are being monitored and logged",
            font=("Segoe UI", 9),
            fg="#666666",
            bg='#1a1a1a'
        ).pack()
        
        self.update_time()
    
    def update_time(self):
        """Cập nhật thời gian"""
        current_time = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        self.time_label.config(text=f"Current Time: {current_time}")
        self.root.after(1000, self.update_time)
    
    def generate_session_id(self):
        """Tạo session ID"""
        return ''.join(random.choices(string.hexdigits.upper(), k=16))
    
    def generate_lock_id(self):
        """Tạo ID 14 ký tự với entropy cao"""
        # Sử dụng multiple sources để tăng entropy
        entropy_sources = [
            os.urandom(8).hex().upper(),
            str(time.time_ns())[-6:],
            hashlib.sha256(getpass.getuser().encode()).hexdigest()[:4].upper()
        ]
        
        base_id = ''.join(entropy_sources)
        characters = string.ascii_uppercase + string.digits
        
        # Trộn thêm ngẫu nhiên
        mixed_id = ''
        for i in range(14):
            if random.random() > 0.5:
                mixed_id += random.choice(characters)
            else:
                mixed_id += base_id[i % len(base_id)]
        
        return mixed_id[:14]
    
    def get_or_create_lock_id(self):
        """Lấy hoặc tạo ID khóa"""
        try:
            if os.path.exists(LOCK_ID_FILE):
                with open(LOCK_ID_FILE, 'r') as f:
                    return f.read().strip()
            else:
                lock_id = self.generate_lock_id()
                with open(LOCK_ID_FILE, 'w') as f:
                    f.write(lock_id)
                subprocess.run(['attrib', '+h', '+s', '+r', LOCK_ID_FILE], shell=True)
                return lock_id
        except Exception as e:
            self.log_event("ID_CREATION_ERROR", str(e))
            return self.generate_lock_id()
    
    def get_or_create_aes_key(self):
        """Tạo hoặc lấy AES key"""
        try:
            if os.path.exists(LOCK_KEY_FILE):
                with open(LOCK_KEY_FILE, 'rb') as f:
                    encrypted_key = f.read()
                # Giải mã key từ registry (trong thực tế cần bảo vệ tốt hơn)
                return self.decrypt_key(encrypted_key)
            else:
                # Tạo key AES 256-bit
                aes_key = os.urandom(32)
                encrypted_key = self.encrypt_key(aes_key)
                with open(LOCK_KEY_FILE, 'wb') as f:
                    f.write(encrypted_key)
                subprocess.run(['attrib', '+h', '+s', '+r', LOCK_KEY_FILE], shell=True)
                return aes_key
        except Exception as e:
            self.log_event("AES_KEY_ERROR", str(e))
            return os.urandom(32)
    
    def encrypt_key(self, key):
        """Mã hóa key với thuật toán đơn giản (nên dùng RSA trong thực tế)"""
        cipher = AES.new(b'SECRET_KEY_32BYTE', AES.MODE_CBC, b'INIT_VECTOR_16B')
        return cipher.encrypt(pad(key, AES.block_size))
    
    def decrypt_key(self, encrypted_key):
        """Giải mã key"""
        cipher = AES.new(b'SECRET_KEY_32BYTE', AES.MODE_CBC, b'INIT_VECTOR_16B')
        return unpad(cipher.decrypt(encrypted_key), AES.block_size)
    
    def setup_system_lock(self):
        """Thiết lập khóa hệ thống nâng cao"""
        # Thêm vào startup
        self.add_to_startup()
        
        # Thiết lập bảo vệ process
        self.setup_process_protection()
        
        # Chạy các thread bảo vệ
        threading.Thread(target=self.process_protector, daemon=True).start()
        threading.Thread(target=self.system_monitor, daemon=True).start()
        threading.Thread(target=self.registry_protector, daemon=True).start()
    
    def add_to_startup(self):
        """Thêm vào startup với multiple locations"""
        locations = [
            (winreg.HKEY_CURRENT_USER, r"Software\Microsoft\Windows\CurrentVersion\Run"),
            (winreg.HKEY_LOCAL_MACHINE, r"Software\Microsoft\Windows\CurrentVersion\Run"),
            (winreg.HKEY_CURRENT_USER, r"Software\Microsoft\Windows\CurrentVersion\RunOnce"),
        ]
        
        current_path = sys.executable + " " + os.path.abspath(__file__)
        
        for hive, key_path in locations:
            try:
                key = winreg.OpenKey(hive, key_path, 0, winreg.KEY_SET_VALUE)
                winreg.SetValueEx(key, APP_NAME, 0, winreg.REG_SZ, current_path)
                winreg.CloseKey(key)
            except:
                pass
    
    def setup_process_protection(self):
        """Thiết lập bảo vệ process"""
        try:
            # Tăng priority
            current_process = psutil.Process()
            current_process.nice(psutil.HIGH_PRIORITY_CLASS)
            
            # Ẩn process (cần driver kernel trong thực tế)
            self.hide_process()
            
        except Exception as e:
            self.log_event("PROCESS_PROTECTION_SETUP_ERROR", str(e))
    
    def hide_process(self):
        """Ẩn process (kỹ thuật cơ bản)"""
        try:
            # Đổi tên process
            for proc in psutil.process_iter(['pid', 'name']):
                if proc.info['pid'] == os.getpid():
                    # Trong thực tế cần dùng kỹ thuật nâng cao hơn
                    pass
            
            # Chạy multiple instances
            for _ in range(2):
                subprocess.Popen(
                    [sys.executable, __file__],
                    creationflags=subprocess.CREATE_NO_WINDOW
                )
                
        except:
            pass
    
    def process_protector(self):
        """Bảo vệ process khỏi bị kill"""
        my_pid = os.getpid()
        
        while True:
            try:
                # Check if main process is running
                if not psutil.pid_exists(my_pid):
                    self.log_event("PROCESS_KILLED", "Main process terminated")
                    # Tự động khởi động lại
                    subprocess.Popen([sys.executable, __file__])
                
                # Kill các process có thể gây hại
                dangerous_processes = [
                    "taskmgr.exe", "cmd.exe", "powershell.exe",
                    "wscript.exe", "cscript.exe", "regedit.exe",
                    "msconfig.exe", "procexp.exe", "procexp64.exe",
                    "tcpview.exe", "autoruns.exe", "processhacker.exe",
                    "ollydbg.exe", "x64dbg.exe", "ida.exe", "wireshark.exe"
                ]
                
                for proc in psutil.process_iter(['pid', 'name']):
                    try:
                        proc_name = proc.info['name'].lower() if proc.info['name'] else ""
                        
                        if any(dangerous in proc_name for dangerous in dangerous_processes):
                            if proc.info['pid'] != my_pid:
                                proc.kill()
                                self.log_event("PROCESS_KILLED", f"Dangerous process: {proc_name}")
                                
                    except (psutil.NoSuchProcess, psutil.AccessDenied):
                        pass
                
                # Bảo vệ registry key
                self.protect_registry_keys()
                
            except Exception as e:
                self.log_event("PROCESS_PROTECTOR_ERROR", str(e))
            
            time.sleep(2)
    
    def protect_registry_keys(self):
        """Bảo vệ registry keys"""
        protected_keys = [
            (winreg.HKEY_CURRENT_USER, r"Software\Microsoft\Windows\CurrentVersion\Run"),
            (winreg.HKEY_CURRENT_USER, r"Software\Microsoft\Windows\CurrentVersion\Policies\System"),
        ]
        
        for hive, key_path in protected_keys:
            try:
                key = winreg.OpenKey(hive, key_path, 0, winreg.KEY_SET_VALUE)
                
                # Set permissions to deny write
                if hive == winreg.HKEY_CURRENT_USER:
                    winreg.SetValueEx(key, APP_NAME, 0, winreg.REG_SZ, 
                                     sys.executable + " " + os.path.abspath(__file__))
                
                winreg.CloseKey(key)
            except:
                pass
    
    def registry_protector(self):
        """Bảo vệ registry liên tục"""
        while True:
            try:
                # Monitor và khôi phục registry nếu bị thay đổi
                self.check_and_restore_registry()
            except:
                pass
            
            time.sleep(10)
    
    def check_and_restore_registry(self):
        """Kiểm tra và khôi phục registry"""
        current_path = sys.executable + " " + os.path.abspath(__file__)
        
        try:
            key = winreg.OpenKey(
                winreg.HKEY_CURRENT_USER,
                r"Software\Microsoft\Windows\CurrentVersion\Run",
                0,
                winreg.KEY_READ
            )
            
            try:
                value, _ = winreg.QueryValueEx(key, APP_NAME)
                if value != current_path:
                    self.log_event("REGISTRY_TAMPERED", "Startup entry modified")
                    self.add_to_startup()
            except WindowsError:
                # Key bị xóa
                self.log_event("REGISTRY_DELETED", "Startup entry deleted")
                self.add_to_startup()
            
            winreg.CloseKey(key)
        except:
            self.add_to_startup()
    
    def system_monitor(self):
        """Giám sát hệ thống"""
        while True:
            try:
                # Chống debug
                self.anti_debug()
                
                # Kiểm tra virtualization
                self.check_virtualization()
                
                # Monitor USB devices
                self.monitor_usb()
                
            except Exception as e:
                self.log_event("SYSTEM_MONITOR_ERROR", str(e))
            
            time.sleep(5)
    
    def anti_debug(self):
        """Kỹ thuật chống debug cơ bản"""
        try:
            # Check for debugger
            if ctypes.windll.kernel32.IsDebuggerPresent():
                self.log_event("DEBUGGER_DETECTED", "Debugger present")
                # Có thể thêm hành động phản ứng ở đây
        except:
            pass
    
    def check_virtualization(self):
        """Kiểm tra môi trường ảo hóa"""
        try:
            # Check common VM processes
            vm_processes = ["vboxservice.exe", "vboxtray.exe", "vmwaretray.exe"]
            for proc in psutil.process_iter(['name']):
                if proc.info['name'].lower() in vm_processes:
                    self.log_event("VIRTUAL_ENV_DETECTED", proc.info['name'])
        except:
            pass
    
    def monitor_usb(self):
        """Giám sát USB devices"""
        try:
            # Đơn giản: kiểm tra ổ đĩa mới
            drives = win32api.GetLogicalDriveStrings()
            drives = drives.split('\000')[:-1]
            
            for drive in drives:
                if drive and win32file.GetDriveType(drive) == win32file.DRIVE_REMOVABLE:
                    self.log_event("USB_DETECTED", drive)
        except:
            pass
    
    def create_database(self):
        """Tạo database để lưu log"""
        try:
            conn = sqlite3.connect(DB_FILE)
            cursor = conn.cursor()
            
            cursor.execute('''
                CREATE TABLE IF NOT EXISTS security_logs (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
                    event_type TEXT,
                    event_data TEXT,
                    session_id TEXT,
                    lock_id TEXT
                )
            ''')
            
            cursor.execute('''
                CREATE TABLE IF NOT EXISTS unlock_attempts (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
                    attempt_key TEXT,
                    is_success INTEGER,
                    ip_address TEXT,
                    session_id TEXT
                )
            ''')
            
            conn.commit()
            conn.close()
            
        except Exception as e:
            self.log_event("DB_CREATION_ERROR", str(e))
    
    def log_event(self, event_type, event_data):
        """Ghi log event"""
        try:
            timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
            log_entry = f"{timestamp} | {event_type} | {event_data} | Session: {self.session_id}"
            
            # Ghi vào file log
            with open(LOG_FILE, 'a') as f:
                f.write(log_entry + "\n")
            
            # Ghi vào database
            conn = sqlite3.connect(DB_FILE)
            cursor = conn.cursor()
            cursor.execute(
                "INSERT INTO security_logs (event_type, event_data, session_id, lock_id) VALUES (?, ?, ?, ?)",
                (event_type, event_data, self.session_id, self.lock_id)
            )
            conn.commit()
            conn.close()
            
        except:
            pass
    
    def check_key(self):
        """Kiểm tra key với AES encryption"""
        if time.time() < self.lock_until:
            remaining = int(self.lock_until - time.time())
            messagebox.showerror(
                "System Locked",
                f"Too many failed attempts!\nSystem locked for {remaining} seconds."
            )
            return
        
        entered_key = self.key_entry.get().strip()
        
        if not entered_key:
            messagebox.showerror("Error", "Please enter the decryption key")
            return
        
        # Ghi lại attempt
        self.log_event("UNLOCK_ATTEMPT", f"Key entered: {entered_key[:4]}****")
        
        # Kiểm tra key
        is_valid = self.validate_aes_key(entered_key)
        
        if is_valid:
            self.log_event("UNLOCK_SUCCESS", "System unlocked")
            self.unlock_system()
        else:
            self.failed_attempts += 1
            remaining = self.max_attempts - self.failed_attempts
            
            self.attempts_label.config(
                text=f"Attempts remaining: {remaining}",
                fg="#ff4444" if remaining <= 2 else "#ffaa44"
            )
            
            if self.failed_attempts >= self.max_attempts:
                self.lock_until = time.time() + 300  # Khóa 5 phút
                messagebox.showerror(
                    "System Locked",
                    "Too many failed attempts! System locked for 5 minutes."
                )
                self.log_event("SYSTEM_TEMP_LOCKED", "5 minute lock activated")
            else:
                messagebox.showerror(
                    "Invalid Key",
                    f"Invalid decryption key! {remaining} attempts remaining."
                )
            
            self.key_entry.delete(0, tk.END)
    
    def validate_aes_key(self, entered_key):
        """Xác thực key với AES encryption"""
        try:
            # Tạo expected key từ lock_id
            expected_key = self.generate_unlock_key(self.lock_id)
            
            # So sánh với key nhập vào
            return entered_key == expected_key
            
        except Exception as e:
            self.log_event("KEY_VALIDATION_ERROR", str(e))
            return False
    
    def generate_unlock_key(self, lock_id):
        """Tạo unlock key từ lock_id dùng AES"""
        try:
            # Tạo cipher với AES key
            cipher = AES.new(self.aes_key, AES.MODE_ECB)
            
            # Mã hóa lock_id
            encrypted = cipher.encrypt(pad(lock_id.encode(), AES.block_size))
            
            # Chuyển sang base64 và lấy phần cần thiết
            b64_encrypted = base64.b64encode(encrypted).decode()
            
            # Tạo key 12 ký tự
            unlock_key = ''.join(
                c for c in b64_encrypted 
                if c.isalnum() and c.isupper()
            )[:12]
            
            # Đảm bảo có đủ độ dài
            if len(unlock_key) < 12:
                unlock_key = unlock_key.ljust(12, 'X')
            
            return unlock_key
            
        except Exception as e:
            self.log_event("KEY_GENERATION_ERROR", str(e))
            # Fallback: dùng phương pháp cũ
            return self.generate_fallback_key(lock_id)
    
    def generate_fallback_key(self, lock_id):
        """Phương pháp dự phòng nếu AES lỗi"""
        # Dùng SHA256 hash
        hash_obj = hashlib.sha256(lock_id.encode())
        hash_hex = hash_obj.hexdigest().upper()
        
        # Lấy 12 ký tự từ hash
        key = hash_hex[:12]
        
        # Đảm bảo format
        key = ''.join(c if c.isalnum() else 'A' for c in key)
        
        return key
    
    def unlock_system(self):
        """Mở khóa hệ thống"""
        self.log_event("UNLOCK_PROCESS_STARTED", "Beginning system unlock")
        
        try:
            self.restore_registry()
            
            self.cleanup_files()
            
            self.log_event("SYSTEM_UNLOCKED", "Successfully unlocked")

            messagebox.showinfo(
                "System Unlocked",
                "System successfully unlocked!\nThe application will now close."
            )
            
            self.root.after(1000, self.root.destroy)
            
        except Exception as e:
            self.log_event("UNLOCK_ERROR", str(e))
            messagebox.showerror("Error", f"Unlock failed: {str(e)}")
    
    def restore_registry(self):
        """Khôi phục registry settings"""
        try:
            locations = [
                (winreg.HKEY_CURRENT_USER, r"Software\Microsoft\Windows\CurrentVersion\Run"),
                (winreg.HKEY_LOCAL_MACHINE, r"Software\Microsoft\Windows\CurrentVersion\Run"),
            ]
            
            for hive, key_path in locations:
                try:
                    key = winreg.OpenKey(hive, key_path, 0, winreg.KEY_SET_VALUE)
                    winreg.DeleteValue(key, APP_NAME)
                    winreg.CloseKey(key)
                except:
                    pass
            
            try:
                key = winreg.OpenKey(
                    winreg.HKEY_CURRENT_USER,
                    r"Software\Microsoft\Windows\CurrentVersion\Policies\System",
                    0,
                    winreg.KEY_SET_VALUE
                )
                winreg.SetValueEx(key, "DisableTaskMgr", 0, winreg.REG_DWORD, 0)
                winreg.CloseKey(key)
            except:
                pass
            
        except Exception as e:
            self.log_event("REGISTRY_RESTORE_ERROR", str(e))
    
    def cleanup_files(self):
        """Dọn dẹp files"""
        files_to_remove = [LOCK_ID_FILE, LOCK_KEY_FILE, LOG_FILE, DB_FILE]
        
        for file_path in files_to_remove:
            try:
                if os.path.exists(file_path):
                    os.remove(file_path)
            except:
                pass
    
    def prevent_close(self):
        """Ngăn chặn đóng cửa sổ"""
        return "break"
    
    def run(self):
        """Chạy ứng dụng"""
        try:
            # Ẩn console
            ctypes.windll.user32.ShowWindow(
                ctypes.windll.kernel32.GetConsoleWindow(), 0
            )
        except:
            pass
        
        self.root.mainloop()


# ========== CHẠY ỨNG DỤNG ==========
if __name__ == "__main__":
    try:
        mutex_name = "Global\\AdvancedScreenLockMutex"
        mutex = ctypes.windll.kernel32.CreateMutexW(None, False, mutex_name)
        
        if ctypes.windll.kernel32.GetLastError() == 183:  # ERROR_ALREADY_EXISTS
            sys.exit(0)
        
        lock = AdvancedScreenLock()
        lock.run()
        
    except Exception as e:
        lock = AdvancedScreenLock()
        lock.run()
