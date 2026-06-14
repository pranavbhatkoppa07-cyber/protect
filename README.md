import os
from cryptography.fernet import Fernet

def generate_and_save_key(key_path="secret.key"):
    """Generates a key and saves it to a file."""
    key = Fernet.generate_key()
    with open(key_path, "wb") as key_file:
        key_file.write(key)
    print(f"🔑 New key generated and saved as '{key_path}'. Keep this safe!")

def load_key(key_path="secret.key"):
    """Loads the key from the current directory."""
    if not os.path.exists(key_path):
        raise FileNotFoundError(f"Key file '{key_path}' not found. Generate a key first.")
    with open(key_path, "rb") as key_file:
        return key_file.read()

def encrypt_file(file_path, key_path="secret.key"):
    """Encrypts the contents of a file."""
    try:
        key = load_key(key_path)
        fernet = Fernet(key)
        
        with open(file_path, "rb") as file:
            file_data = file.read()
            
        encrypted_data = fernet.encrypt(file_data)
        
        with open(file_path, "wb") as file:
            file.write(encrypted_data)
            
        print(f"🔒 File '{file_path}' successfully encrypted!")
    except Exception as e:
        print(f"Error during encryption: {e}")

def decrypt_file(file_path, key_path="secret.key"):
    """Decrypts the contents of a file back to original format."""
    try:
        key = load_key(key_path)
        fernet = Fernet(key)
        
        with open(file_path, "rb") as file:
            encrypted_data = file.read()
            
        decrypted_data = fernet.decrypt(encrypted_data)
        
        with open(file_path, "wb") as file:
            file.write(decrypted_data)
            
        print(f"🔓 File '{file_path}' successfully restored/decrypted!")
    except Exception as e:
        print(f"Error during decryption: {e}. Check if you are using the correct key.")

def main():
    print("--- File Protection Utility ---")
    print("1. Generate Secret Key")
    print("2. Encrypt File (Protect)")
    print("3. Decrypt File (Restore)")
    
    choice = input("\nChoose an option (1-3): ").strip()
    
    if choice == "1":
        generate_and_save_key()
    elif choice in ["2", "3"]:
        target_file = input("Enter the path/name of the target file (e.g., data.txt): ").strip()
        if not os.path.exists(target_file):
            print("❌ File does not exist! Please check the file path.")
            return
            
        if choice == "2":
            encrypt_file(target_file)
        else:
            decrypt_file(target_file)
    else:
        print("Invalid option chosen.")

if __name__ == "__main__":
    main()
