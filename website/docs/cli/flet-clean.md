import os
import re
import shutil

# ==================== الألوان ====================
class C:
    RESET   = '\033[0m'
    BOLD    = '\033[1m'
    RED     = '\033[91m'
    GREEN   = '\033[92m'
    YELLOW  = '\033[93m'
    CYAN    = '\033[96m'
    MAGENTA = '\033[95m'
    WHITE   = '\033[97m'
    GRAY    = '\033[90m'

def c(text, color): return f"{color}{text}{C.RESET}"
def clear(): os.system('clear' if os.name == 'posix' else 'cls')

# ==================== الإعدادات ====================
DOWNLOAD_PATH = "/storage/emulated/0/Download"
OUTPUT_PATH = os.path.join(DOWNLOAD_PATH, "Boku_Levels")
DATA_FILE = os.path.join(DOWNLOAD_PATH, "Data.txt")

DEFAULT_DATA = "Zoom|Zoom:0¦Filter|Color:Null|Bloom:1|Contrast:16|Blur:0|Chromatic_Aberration:0|Noise__Intensity:0|Noise__Size:6|Noise__Softness:0|Vignette__Size:0|Vignette__Transparency:0|Vignette__Aperture:0|Fisheye:0"
DEFAULT_ENCRYPT = "TtgR97qXOEx+9uZQTkw90g=="

ARABIC_NAMES = {
    "EyeRP": "العين اليمنى", "EyeLP": "العين اليسرى", "NoseP": "الأنف", "MouthP": "الفم",
    "BrowRP": "الحاجب الأيمن", "BrowLP": "الحاجب الأيسر", "EarRP": "الأذن اليمنى", "EarLP": "الأذن اليسرى",
    "Hand_RP": "اليد اليمنى", "Hand_LP": "اليد اليسرى", "FootRP": "القدم اليمنى", "FootLP": "القدم اليسرى",
    "FaceAddUpRP": "احمرار الخد الأيمن", "FaceAddUpLP": "احمرار الخد الأيسر",
    "EyeAddRP": "إضافة العين اليمنى", "EyeAddLP": "إضافة العين اليسرى", "ForeheadP": "الجبين/الشامة",
    "HatP": "القبعة", "NeckwearP": "طوق الرقبة", "HeadphoneP": "السماعة", "OverheadP": "الإكليل",
    "Headwear1P": "إكسسوار 1", "Headwear2P": "إكسسوار 2", "Headwear3P": "إكسسوار 3", 
    "Headwear4P": "إكسسوار 4", "Headwear5P": "إكسسوار 5", "Headwear6P": "إكسسوار 6",
    "Headwear7P": "إكسسوار 7", "Headwear8P": "إكسسوار 8", "Headwear9P": "إكسسوار 9",
}

# ==================== القسم الأول: صناعة العوالم ====================
def create_level(img_path, level_name):
    level_dir = os.path.join(OUTPUT_PATH, level_name)
    if os.path.exists(level_dir):
        shutil.rmtree(level_dir)
    os.makedirs(level_dir)

    try:
        shutil.copy2(img_path, os.path.join(level_dir, "Screenshot_Origin.png"))
        shutil.copy2(img_path, os.path.join(level_dir, "Screenshot_Filter.png"))
        print(c("✅ تم إنشاء الصور (Screenshot_Origin.png, Screenshot_Filter.png)", C.GREEN))
    except Exception as e:
        print(c(f"❌ خطأ في نسخ الصورة: {e}", C.RED))
        return False

    try:
        with open(os.path.join(level_dir, "Data.txt"), "w", encoding="utf-8") as f:
            f.write(DEFAULT_DATA)
        with open(os.path.join(level_dir, "Name.txt"), "w", encoding="utf-8") as f:
            f.write(level_name)
        with open(os.path.join(level_dir, "Encrypt.txt"), "w", encoding="utf-8") as f:
            f.write(DEFAULT_ENCRYPT)
        print(c("✅ تم إنشاء ملفات (Data, Name, Encrypt)", C.GREEN))
    except Exception as e:
        print(c(f"❌ خطأ في الملفات النصية: {e}", C.RED))
        return False

    return level_dir

def tool_create_world():
    clear()
    print(c("="*58, C.CYAN))
    print(c("🖼️ صانع عوالم بوكو بوكو 🖼️".center(58), C.BOLD + C.YELLOW))
    print(c("="*58, C.CYAN))

    if not os.path.exists(OUTPUT_PATH):
        os.makedirs(OUTPUT_PATH)

    exts = ('.jpg', '.jpeg', '.png', '.webp')
    files = [f for f in os.listdir(DOWNLOAD_PATH) if f.lower().endswith(exts)]

    if not files:
        print(c("\n❌ لا توجد صور في مجلد Download!", C.RED))
        input(c("\nاضغط Enter للعودة...", C.GRAY))
        return

    print(c("\n📁 الصور المتاحة:", C.BOLD + C.WHITE))
    for i, f in enumerate(files, 1):
        print(c(f"  [{i}] {f}", C.WHITE))

    try:
        choice = int(input(c("\n🎯 اختر رقم الصورة ❯ ", C.BOLD + C.YELLOW))) - 1
        if not (0 <= choice < len(files)):
            print(c("❌ رقم غير صحيح.", C.RED))
            input(c("\nاضغط Enter للعودة...", C.GRAY))
            return
    except ValueError:
        print(c("❌ الرجاء إدخال رقم.", C.RED))
        input(c("\nاضغط Enter للعودة...", C.GRAY))
        return

    selected_img = os.path.join(DOWNLOAD_PATH, files[choice])
    level_name = input(c("📝 اسم المجلد (مثلاً 1__1000): ", C.CYAN)).strip()
    if not level_name:
        level_name = "1__1000"

    print(c(f"\n⏳ جاري إنشاء العالم {level_name}...", C.BOLD + C.WHITE))
    result = create_level(selected_img, level_name)
    
    if result:
        print(c("\n" + "="*58, C.GREEN))
        print(c("✅ تم إنشاء العالم بنجاح!", C.BOLD + C.GREEN))
        print(c(f"📁 المسار: {result}", C.WHITE))
        print(c("\n📌 الخطوة الأخيرة:", C.YELLOW))
        print(c("1. استخدم ZArchiver لنسخ هذا المجلد.", C.WHITE))
        print(c("2. ضعه في: Android/data/com.pixticle.bokuboku/files/save/models", C.WHITE))
        print(c("="*58, C.GREEN))
    
    input(c("\nاضغط Enter للعودة...", C.GRAY))

# ==================== القسم الثاني: تعديل الإحداثيات ====================
def tool_edit_coordinates():
    clear()
    print(c("="*58, C.CYAN))
    print(c("🌍 أداة تعديل الإحداثيات (Data.txt) 🌍".center(58), C.BOLD + C.YELLOW))
    print(c("="*58, C.CYAN))

    if not os.path.exists(DATA_FILE):
        print(c("\n❌ الملف غير موجود. انسخ Data.txt إلى مجلد Download.", C.RED))
        input(c("\nاضغط Enter للعودة...", C.GRAY))
        return

    try:
        with open(DATA_FILE, "r", encoding="utf-8") as f:
            code = f.read()
    except Exception as e:
        print(c(f"❌ خطأ في قراءة الملف: {e}", C.RED))
        input(c("\nاضغط Enter للعودة...", C.GRAY))
        return

    current_positions = dict(re.findall(r'([a-zA-Z0-9_]+P):([-0-9.,]+)', code))
    
    if not current_positions:
        print(c("\n❌ لم يتم العثور على أي قطع قابلة للتحريك.", C.RED))
        input(c("\nاضغط Enter للعودة...", C.GRAY))
        return

    items_list = list(current_positions.keys())
    
    while True:
        clear()
        print(c("="*58, C.CYAN))
        print(c("🌍 أداة تعديل الإحداثيات (Data.txt) 🌍".center(58), C.BOLD + C.YELLOW))
        print(c("="*58, C.CYAN))
        print(c(f"\n✅ تم العثور على {len(current_positions)} قطعة:\n", C.GREEN))
        
        for i, key in enumerate(items_list):
            name_ar = ARABIC_NAMES.get(key, key)
            print(c(f"  {i+1}. {name_ar} ", C.WHITE) + c(f"({key})", C.GRAY) + c(f" | الحالي: {current_positions[key]}", C.CYAN))
            
        print(c("\n" + "="*58, C.CYAN))
        print(c("💡 اكتب الإحداثيات (مثال: 64,54 أو 64 54) أو 'خروج' للحفظ.", C.YELLOW))
        print(c("="*58, C.CYAN))

        choice = input(c("\nأدخل رقم القطعة ❯ ", C.BOLD + C.YELLOW)).strip()
        
        if choice == 'خروج':
            break
            
        try:
            index = int(choice) - 1
            if 0 <= index < len(items_list):
                target_key = items_list[index]
                name_ar = ARABIC_NAMES.get(target_key, target_key)
                
                raw_input = input(c(f"أدخل الإحداثيات لـ ({name_ar}) ❯ ", C.CYAN))
                
                clean_input = raw_input.replace('،', ',').replace(' ', ',')
                parts = [p for p in clean_input.split(',') if p]
                
                if len(parts) == 2:
                    x = parts[0]
                    y = parts[1]
                    
                    if re.match(r'^-?\d+(\.\d+)?$', x) and re.match(r'^-?\d+(\.\d+)?$', y):
                        final_pos = f"{x},{y}"
                        old_pattern = f"{target_key}:{current_positions[target_key]}"
                        new_pattern = f"{target_key}:{final_pos}"
                        code = code.replace(old_pattern, new_pattern)
                        current_positions[target_key] = final_pos
                        print(c(f"✅ تم تحريك ({name_ar}) إلى {final_pos}.", C.GREEN))
                        input(c("\nاضغط Enter للمتابعة...", C.GRAY))
                    else:
                        print(c("❌ خطأ: يجب أن تكون القيم أرقاماً فقط (مثل 64,54).", C.RED))
                        input(c("\nاضغط Enter للمتابعة...", C.GRAY))
                else:
                    print(c("❌ خطأ: يجب إدخال رقمين فقط (مثال: 64,54 أو 64 54).", C.RED))
                    input(c("\nاضغط Enter للمتابعة...", C.GRAY))
            else:
                print(c("❌ رقم غير صحيح.", C.RED))
                input(c("\nاضغط Enter للمتابعة...", C.GRAY))
        except ValueError:
            print(c("❌ الرجاء إدخال رقم صحيح أو 'خروج'.", C.RED))
            input(c("\nاضغط Enter للمتابعة...", C.GRAY))
            
    try:
        with open(DATA_FILE, "w", encoding="utf-8") as f:
            f.write(code)
        print(c("\n✅ تم حفظ جميع التعديلات في Data.txt!", C.BOLD + C.GREEN))
        print(c("📌 انسخ الملف إلى اللعبة واستبدل القديم.", C.YELLOW))
    except Exception as e:
        print(c(f"\n❌ خطأ في الحفظ: {e}", C.RED))
        
    input(c("\nاضغط Enter للعودة...", C.GRAY))

# ==================== القائمة الرئيسية ====================
def main():
    while True:
        clear()
        print(c("="*58, C.CYAN))
        print(c("🛠️ الأداة الشاملة لبوكو بوكو 🛠️".center(58), C.BOLD + C.YELLOW))
        print(c("👑 من صنع: أبو هاجر العتيق 👑".center(58), C.BOLD + C.MAGENTA))
        print(c("="*58, C.CYAN))
        
        print(c("\n  [1] ", C.GREEN) + "صناعة عالم جديد من صورة")
        print(c("  [2] ", C.CYAN) + "تعديل إحداثيات الملابس (Data.txt)")
        print(c("  [3] ", C.RED) + "خروج")
        
        choice = input(c("\n🎯 اختيارك ❯ ", C.BOLD + C.YELLOW)).strip()
        
        if choice == '1':
            tool_create_world()
        elif choice == '2':
            tool_edit_coordinates()
        elif choice == '3':
            print(c("\n👋 إلى اللقاء يا أبو هاجر!", C.BOLD + C.YELLOW))
            break
        else:
            print(c("\n❌ اختيار غير صحيح.", C.RED))
            input(c("اضغط Enter للمتابعة...", C.GRAY))

if __name__ == "__main__":
    main()
