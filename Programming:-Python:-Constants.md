```markdown
# **🐍 Python Constant Conventions**

**What Are Constants?**  
Constants in Python are variables meant to stay unchanged during execution. Unlike other languages (e.g., C++ with `const`), Python doesn’t enforce immutability—it’s a convention signaled by naming.

**Naming Rules (PEP 8):**  
- **ALL_UPPERCASE**: Use uppercase letters with underscores separating words (e.g., `LOG_CHANNEL_ID`).  
- Signals intent: "This shouldn’t change!"  
- Example from XGC Bot: `XGC_ADMINS_ROLE_ID = 1069107794525036567`.

**Key Points:**  
- **Case Doesn’t Affect Code**: Python is case-sensitive (`LOG_CHANNEL_ID` ≠ `log_channel_id`), but capitalization alone doesn’t make it a constant—convention does.  
- **No Enforcement**: You *can* reassign `LOG_CHANNEL_ID = 123`, but you *shouldn’t*.  
- **Contrast with Variables**: Lowercase (e.g., `temp_value`) is for mutable values.

**Best Practices:**  
- Define constants at the module level (top of your file).  
- Group related constants (e.g., `DEVOPS_ROLE_ID`, `XGC_ADMINS_ROLE_ID`).  
- Avoid redundancy—don’t define `LOG_CHANNEL` and `LOG_CHANNEL_ID` for the same value.  
- Use comments for clarity (e.g., `# XGC Bot Logs channel ID`).

**Why It Matters:**  
- Readability: `SERVER_ID` screams "constant" vs. `server_id`.  
- Teamwork: Consistent naming helps others (or future you) maintain code like `XGCC_Slim_GrokRefactor_V1.py`.

**Example (XGC Bot):**  
```python
SERVER_ID = 829181609156411463      # Xieon's Gaming Corner server ID
XIEON_DUID = 745733120510394466     # Xieon's Discord ID
LOG_CHANNEL_ID = 1346650662418645023# XGC Bot Logs channel ID