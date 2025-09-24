import tkinter as tk

class Calculator:
    def __init__(self, master):
        self.master = master
        master.title("Calculator")

        self.calculation = ""

        # Display entry field
        self.entry = tk.Entry(master, width=30, borderwidth=5, font=('Arial', 16))
        self.entry.grid(row=0, column=0, columnspan=4, padx=10, pady=10)

        # Define buttons
        buttons = [
            '7', '8', '9', '/',
            '4', '5', '6', '*',
            '1', '2', '3', '-',
            '0', '.', '=', '+'
        ]

        # Create and place buttons
        row_val = 1
        col_val = 0
        for button in buttons:
            if button == '=':
                tk.Button(master, text=button, padx=20, pady=20, command=self.calculate).grid(row=row_val, column=col_val)
            elif button == '/':
                tk.Button(master, text='÷', padx=20, pady=20, command=lambda b=button: self.add_to_calculation(b)).grid(row=row_val, column=col_val)
            elif button == '*':
                tk.Button(master, text='×', padx=20, pady=20, command=lambda b=button: self.add_to_calculation(b)).grid(row=row_val, column=col_val)
            else:
                tk.Button(master, text=button, padx=20, pady=20, command=lambda b=button: self.add_to_calculation(b)).grid(row=row_val, column=col_val)
            
            col_val += 1
            if col_val > 3:
                col_val = 0
                row_val += 1

        # Clear button
        tk.Button(master, text="Clear", padx=20, pady=20, command=self.clear_calculation).grid(row=row_val, column=0, columnspan=4)

    def add_to_calculation(self, symbol):
        self.calculation += str(symbol)
        self.update_entry()

    def calculate(self):
        try:
            # Replace '×' and '÷' with '*' and '/' for evaluation
            display_calculation = self.calculation.replace('×', '*').replace('÷', '/')
            self.calculation = str(eval(display_calculation))
            self.update_entry()
        except Exception as e:
            self.calculation = "Error"
            self.update_entry()

    def clear_calculation(self):
        self.calculation = ""
        self.update_entry()

    def update_entry(self):
        self.entry.delete(0, tk.END)
        self.entry.insert(0, self.calculation)

# Main part of the application
if __name__ == "__main__":
    root = tk.Tk()
    my_calculator = Calculator(root)
    root.mainloop()
