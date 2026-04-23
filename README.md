# masalalarrrf



class Password:
    def __init__(self, password):
        self.password = password

    def check(self):
        return "Zaif parol" if len(self.password) < 6 else "Kuchli parol"
