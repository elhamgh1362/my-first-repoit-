# my-first-repoit-
just testing github
# create_file.py

import os

# نام فایل و مسیر
file_name = "new_file.txt"

# محتوای اولیه فایل
content = """این یک فایل ایجاد شده خودکار است.
می‌توانید اینجا محتوای دلخواه خود را اضافه کنید."""

# بررسی اینکه فایل از قبل وجود ندارد
if not os.path.exists(file_name):
    with open(file_name, "w", encoding="utf-8") as f:
        f.write(content)
    print(f"فایل '{file_name}' با موفقیت ایجاد شد.")
else:
    print(f"فایل '{file_name}' از قبل وجود دارد.")
