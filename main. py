
from kivy.app import App
from kivy.uix.boxlayout import BoxLayout
from kivy.uix.gridlayout import GridLayout
from kivy.uix.button import Button
from kivy.uix.label import Label
from kivy.metrics import dp


class HishaamCalculator(App):

    def build(self):
        self.expression = ""

        main = BoxLayout(
            orientation="vertical",
            padding=dp(10),
            spacing=dp(10)
        )

        title = Label(
            text="HISHAAM CALCULATOR",
            font_size="22sp",
            bold=True,
            color=(0, 0.65, 1, 1),
            size_hint_y=0.12
        )
        main.add_widget(title)

        self.display = Label(
            text="0",
            font_size="40sp",
            halign="right",
            valign="middle",
            color=(1, 1, 1, 1),
            size_hint_y=0.25
        )
        self.display.bind(
            size=lambda obj, size: setattr(obj, "text_size", size)
        )
        main.add_widget(self.display)

        grid = GridLayout(
            cols=4,
            spacing=dp(5)
        )

        buttons = [
            "AC", "(", ")", "/",
            "7", "8", "9", "*",
            "4", "5", "6", "-",
            "1", "2", "3", "+",
            "0", ".", "DEL", "="
        ]

        for value in buttons:
            color = (0.1, 0.3, 0.8, 1)

            if value == "AC":
                color = (0.85, 0.1, 0.15, 1)
            elif value == "DEL":
                color = (0.9, 0.4, 0, 1)
            elif value in ["/", "*", "-", "+", "="]:
                color = (0, 0.35, 0.9, 1)

            btn = Button(
                text=value,
                font_size="20sp",
                background_normal="",
                background_color=color
            )

            btn.bind(
                on_press=lambda instance, v=value:
                self.press(v)
            )

            grid.add_widget(btn)

        main.add_widget(grid)

        return main

    def press(self, value):

        if value == "AC":
            self.expression = ""

        elif value == "DEL":
            self.expression = self.expression[:-1]

        elif value == "=":
            try:
                allowed = "0123456789.+-*/() "
                if all(c in allowed for c in self.expression):
                    result = eval(
                        self.expression,
                        {"__builtins__": None},
                        {}
                    )
                    self.expression = str(result)
                else:
                    self.expression = "Error"

            except Exception:
                self.expression = "Error"

        else:
            if self.expression == "Error":
                self.expression = ""
            self.expression += value

        self.display.text = self.expression or "0"


if __name__ == "__main__":
    HishaamCalculator().run()
