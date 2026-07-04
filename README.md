import tkinter as tk
from tkinter import ttk
from tkinter import filedialog

selected_image = ""
start_button = tk.Button(
    window,
    text="▶ Start Process",
    font=("Arial", 12),
    command=start_process
)

start_button.pack(pady=5)

image_label = tk.Label(
    window,
    text="Selected Image : None",
    font=("Arial", 11)
)
image_label.pack(pady=5)


def start_process():

    if selected_image == "":
        status_label.config(text="Status: Select an image first")
        return

    progress["value"] = 10
    status_label.config(text="Status: Reading Image...")
    window.update()

    window.after(700)

    progress["value"] = 40
    status_label.config(text="Status: Running OCR...")
    window.update()

    window.after(700)

    progress["value"] = 70
    status_label.config(text="Status: Extracting Data...")
    window.update()

    window.after(700)

    progress["value"] = 100
    status_label.config(text="Status: Finished ✅")
    window.update()

window = tk.Tk()

window.title("Mobile Price Compare")
window.geometry("1000x650")


# -----------------------------
# انتخاب عکس
# -----------------------------
def open_image():
    global selected_image

    store_name = store_entry.get().strip()

    if store_name == "":
        status_label.config(text="Status: Please enter store name")
        return

    file_path = filedialog.askopenfilename(
        title="Select Image",
        filetypes=[
            ("Image Files", "*.jpg *.jpeg *.png *.webp *.bmp")
        ]
    )

    if file_path:
        selected_image = file_path

        image_name = file_path.split("/")[-1]
        image_label.config(text=f"Selected Image: {image_name}")

        status_label.config(text="Status: Image Selected")

# -----------------------------
# عنوان برنامه
# -----------------------------
title = tk.Label(
    window,
    text="📱 Mobile Price Compare",
    font=("Arial", 20, "bold")
)
title.pack(pady=15)


# -----------------------------
# نام فروشگاه
# -----------------------------
store_label = tk.Label(
    window,
    text="Store Name",
    font=("Arial", 12)
)
store_label.pack()

store_entry = tk.Entry(
    window,
    width=35,
    font=("Arial", 12)
)
store_entry.pack(pady=5)


# -----------------------------
# دکمه انتخاب عکس
# -----------------------------
button = tk.Button(
    window,
    text="📂 Select Image",
    font=("Arial", 12),
    command=open_image
)
button.pack(pady=15)


# -----------------------------
# جدول
# -----------------------------
progress = ttk.Progressbar(
    window,
    orient="horizontal",
    length=500,
    mode="determinate"
)

progress.pack(pady=10)

status_label = tk.Label(
    window,
    text="Status: Ready",
    font=("Arial", 11)
)

status_label.pack()

columns = (
    "Store",
    "Phone",
    "Storage",
    "Color",
    "Price"
)

table = ttk.Treeview(
    window,
    columns=columns,
    show="headings"
)

for col in columns:
    table.heading(col, text=col)
    table.column(col, width=180)

table.pack(
    fill="both",
    expand=True,
    padx=20,
    pady=20
)

window.mainloop()
