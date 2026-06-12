# Lesson-12
class BankAccount:
    def __init__(self, ism, qoldiq=0):
        self.ism = ism
        self._qoldiq = qoldiq  # Inkapsulyatsiya uchun himoyalangan o'zgaruvchi
        self.tarix = []
        
        # Boshlang'ich hisob ochilganini tarixga yozish
        self._tarix_qoshish("Hisob ochildi", qoldiq)

    def _tarix_qoshish(self, amal, summa):
        """Ichki metod: Har bir amalni tarixga yozib boradi"""
        self.tarix.append({
            "amal": amal,
            "summa": summa,
            "joriy_qoldiq": self._qoldiq
        })

    def pul_qoyish(self, summa):
        if summa <= 0:
            raise ValueError("Kiritilgan summa 0 dan katta bo'lishi kerak!")
        self._qoldiq += summa
        self._tarix_qoshish("Pul qo'yildi", summa)
        print(f"✅ {self.ism}: Hisobga {summa} so'm qo'shildi.")

    def pul_chiqarish(self, summa):
        if summa <= 0:
            raise ValueError("Chiqariladigan summa 0 dan katta bo'lishi kerak!")
        if self._qoldiq < summa:
            print(f"❌ {self.ism}: Hisobda mablag' yetarli emas! (Qoldiq: {self._qoldiq})")
            return False
        
        self._qoldiq -= summa
        self._tarix_qoshish("Pul chiqarildi", summa)
        print(f"💸 {self.ism}: Hisobdan {summa} so'm chiqarildi.")
        return True

    def qoldiq_korish(self):
        print(f"💳 {self.ism} hisobidagi qoldiq: {self._qoldiq} so'm.")
        return self._qoldiq

    def transfer(self, qabul_qiluvchi, summa):
        if not isinstance(qabul_qiluvchi, BankAccount):
            raise ValueError("Noto'g'ri hisob raqami!")
        
        print(f"🔄 {self.ism} -> {qabul_qiluvchi.ism} ga {summa} so'm o'tkazmoqda...")
        # Pul chiqarish muvaffaqiyatli bo'lsagina qabul qiluvchiga qo'shiladi
        if self.pul_chiqarish(summa):
            qabul_qiluvchi.pul_qoyish(summa)
            self._tarix_qoshish(f"O'tkazma: -> {qabul_qiluvchi.ism}", summa)
            print("✨ O'tkazma muvaffaqiyatli yakunlandi!")
            return True
        else:
            print("❌ O'tkazma rad etildi.")
            return False

    def __str__(self):
        return f"Foydalanuvchi: {self.ism} | Qoldiq: {self._qoldiq} so'm"


# Inheritance (Vorislik) - Premium Hisob
class PremiumAccount(BankAccount):
    def __init__(self, ism, qoldiq=0, kredit_limiti=100000):
        # Ota klassning __init__ metodini chaqirish
        super().__init__(ism, qoldiq)
        self.kredit_limiti = kredit_limiti

    def pul_chiqarish(self, summa):
        """Ota klassning pul_chiqarish metodini polimorfizm orqali kengaytiramiz"""
        if summa <= 0:
            raise ValueError("Chiqariladigan summa 0 dan katta bo'lishi kerak!")
        
        # Premium foydalanuvchi o'z puli + kredit limiti doirasida pul chiqarishi mumkin
        if self._qoldiq + self.kredit_limiti < summa:
            print(f"❌ {self.ism}: Kredit limiti yetarli emas! (Mavjud: {self._qoldiq + self.kredit_limiti})")
            return False
        
        self._qoldiq -= summa
        self._tarix_qoshish("Pul chiqarildi (Premium/Kredit)", summa)
        print(f"💎 Premium {self.ism}: Hisobdan {summa} so'm yechildi (Kredit ishlatilgan bo'lishi mumkin).")
        return True

    def __str__(self):
        return f"💎 Premium Foydalanuvchi: {self.ism} | Qoldiq: {self._qoldiq} so'm | Kredit Limiti: {self.kredit_limiti} so'm"
