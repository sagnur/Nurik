# Visual Studio Windows Formsda oddiy kalkulyator (sodda usul)

Quyidagi misol **boshlovchilar uchun** yozilgan. Kodlar qisqa va tushunarli.

## 1) Yangi loyiha ochish

1. Visual Studio -> **Create a new project**
2. **Windows Forms App (.NET Framework)** yoki **Windows Forms App (.NET)** tanlang.
3. Loyiha nomi: `OddiyKalkulyator`
4. `Form1` ochilgach dizayn qismida quyidagilarni joylashtiring:
   - 2 ta `TextBox`: `txtA`, `txtB`
   - 1 ta `Label`: `lblNatija` (text: `Natija: 0`)
   - 4 ta `Button`:
     - `btnQoshish` (Text: `+`)
     - `btnAyirish` (Text: `-`)
     - `btnKopaytirish` (Text: `*`)
     - `btnBolish` (Text: `/`)

## 2) Form1.cs kodi (eng sodda)

`Form1.cs` ichiga quyidagicha yozing:

```csharp
using System;
using System.Windows.Forms;

namespace OddiyKalkulyator
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();

            // Tugmalarni eventlarga bog'lash
            btnQoshish.Click += BtnQoshish_Click;
            btnAyirish.Click += BtnAyirish_Click;
            btnKopaytirish.Click += BtnKopaytirish_Click;
            btnBolish.Click += BtnBolish_Click;
        }

        // TextBox qiymatlarini olish uchun yordamchi funksiya
        private bool SonlarniOlish(out double a, out double b)
        {
            bool aOk = double.TryParse(txtA.Text, out a);
            bool bOk = double.TryParse(txtB.Text, out b);

            if (!aOk || !bOk)
            {
                MessageBox.Show("Iltimos, son kiriting!");
                return false;
            }

            return true;
        }

        private void BtnQoshish_Click(object sender, EventArgs e)
        {
            if (!SonlarniOlish(out double a, out double b)) return;
            lblNatija.Text = "Natija: " + (a + b);
        }

        private void BtnAyirish_Click(object sender, EventArgs e)
        {
            if (!SonlarniOlish(out double a, out double b)) return;
            lblNatija.Text = "Natija: " + (a - b);
        }

        private void BtnKopaytirish_Click(object sender, EventArgs e)
        {
            if (!SonlarniOlish(out double a, out double b)) return;
            lblNatija.Text = "Natija: " + (a * b);
        }

        private void BtnBolish_Click(object sender, EventArgs e)
        {
            if (!SonlarniOlish(out double a, out double b)) return;

            if (b == 0)
            {
                MessageBox.Show("0 ga bo'lish mumkin emas!");
                return;
            }

            lblNatija.Text = "Natija: " + (a / b);
        }
    }
}
```

## 3) Juda qisqa tushuntirish

- `TryParse` xatolik bermasdan sonni tekshiradi.
- Har tugmada bir xil qadam:
  1. Sonlarni olish
  2. Amalni bajarish
  3. Natijani `lblNatija` ga chiqarish
- Bo'lishda `b == 0` alohida tekshiriladi.

## 4) Yaxshilash uchun (keyingi bosqich)

- `Enter` bosilganda hisoblash
- `Clear` tugmasi qo'shish
- Natijani 2 xonagacha formatlash: `ToString("0.00")`

