# Код основной активности GameLevels.class
## В нем с помощью метода putExtra() метода Intent() мы передаем значения в другую активность

`import android.content.Intent;`

`import android.content.SharedPreferences;`
`import android.os.Bundle;`
`import android.text.TextUtils;`
`import android.view.View;`
`import android.view.Window;`
`import android.view.WindowManager;`
`import android.widget.Button;`
`import android.widget.TextView;`
`import android.widget.Toast;`

`import androidx.annotation.Nullable;`
`import androidx.appcompat.app.AppCompatActivity;`

`import com.android.billingclient.api.BillingClient;`
`import com.android.billingclient.api.BillingClientStateListener;`
`import com.android.billingclient.api.BillingFlowParams;`
`import com.android.billingclient.api.Purchase;`
`import com.android.billingclient.api.PurchasesUpdatedListener;`
`import com.android.billingclient.api.SkuDetails;`
`import com.android.billingclient.api.SkuDetailsParams;`
`import com.android.billingclient.api.SkuDetailsResponseListener;`

`import java.util.ArrayList;`
`import java.util.HashMap;`
`import java.util.List;`
`import java.util.Map;`


`public class GameLevels extends AppCompatActivity {`
    `private BillingClient mBillingClient;`
   ` private Map<String, SkuDetails> mSkuDetailsMap = new HashMap<>();`

    private String mSkuId = "support1";

    private Toast continueToast;
    Array array = new Array();

    int level = 0;


    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.gamelevels);

        initBilling();

        SharedPreferences save = getSharedPreferences("Save", MODE_PRIVATE);
        level = save.getInt("Level", 1);

        Window w = getWindow();
        w.setFlags(WindowManager.LayoutParams.FLAG_FULLSCREEN, WindowManager.LayoutParams.FLAG_FULLSCREEN);
        //возвращаемся в главное меню
        Button button_back = findViewById(R.id.button_back);
        button_back.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                try {
                    Intent intent = new Intent(GameLevels.this, MainActivity.class);
                    startActivity(intent);
                    finish();
                } catch (Exception e) {
                }
            }
        });


        final int[] x = {R.id.textView1, R.id.textView2, R.id.textView3, R.id.textView4,
                R.id.textView5, R.id.textView6, R.id.textView7, R.id.textView8, R.id.textView9,
                R.id.textView10, R.id.textView11, R.id.textView12, R.id.textView13, R.id.textView14,
                R.id.textView15, R.id.textView16, R.id.textView17, R.id.textView18, R.id.textView10,
                R.id.textView20, R.id.textView21, R.id.textView22, R.id.textView23, R.id.textView24,
                R.id.textView25, R.id.textView26, R.id.textView27, R.id.textView28, R.id.textView29,
                R.id.textView30,};


        for (int i = 1; i < level; i++) {
            TextView tv = findViewById(x[i]);
            tv.setText("" + (i + 1));
            tv.setBackgroundResource(R.drawable.button_gamelevels);
        }


    }


    private void initBilling() {
        mBillingClient = BillingClient.newBuilder(this).setListener(new PurchasesUpdatedListener() {
            @Override
            public void onPurchasesUpdated(int responseCode, @Nullable List<Purchase> purchases) {
                if (responseCode == BillingClient.BillingResponse.OK && purchases != null) {
                    //here when purchase completed

                }
            }
        }).build();
        mBillingClient.startConnection(new BillingClientStateListener() {
            @Override
            public void onBillingSetupFinished(@BillingClient.BillingResponse int billingResponseCode) {
                if (billingResponseCode == BillingClient.BillingResponse.OK) {
                    //below you can query information about products and purchase
                    querySkuDetails(); //query for products

                }
            }

            @Override
            public void onBillingServiceDisconnected() {
                //here when something went wrong, e.g. no internet connection
            }
        });
    }

    private void querySkuDetails() {
        SkuDetailsParams.Builder skuDetailsParamsBuilder = SkuDetailsParams.newBuilder();
        List<String> skuList = new ArrayList<>();
        skuList.add(mSkuId);
        skuDetailsParamsBuilder.setSkusList(skuList).setType(BillingClient.SkuType.INAPP);
        mBillingClient.querySkuDetailsAsync(skuDetailsParamsBuilder.build(), new SkuDetailsResponseListener() {
            @Override
            public void onSkuDetailsResponse(int responseCode, List<SkuDetails> skuDetailsList) {
                if (responseCode == 0) {
                    for (SkuDetails skuDetails : skuDetailsList) {
                        mSkuDetailsMap.put(skuDetails.getSku(), skuDetails);
                    }
                }
            }
        });
    }


    public void launchBilling(String skuId) {
        BillingFlowParams billingFlowParams = BillingFlowParams.newBuilder()
                .setSkuDetails(mSkuDetailsMap.get(skuId))
                .build();
        mBillingClient.launchBillingFlow(this, billingFlowParams);
    }


    public void onClick(View v) {
        switch (v.getId()) {
            case R.id.appSupport: //нажатие на помощь
                launchBilling(mSkuId);
                break;
            case R.id.textView1: //1 уровень
                Intent level1 = new Intent(GameLevels.this, Levels.class);
                level1.putExtra("text_levels", getString(R.string.level1)); //задаем название уровня и создаем ключ "text_levels"
                level1.putExtra("text_color", getColor(R.color.white));//задаем цвет текста и создаем ключ "text_color"
                level1.putExtra("background", R.drawable.level1);//задаем фон уровня и создаем ключ "background"
                level1.putExtra("previewImg", R.drawable.previewimgone);//задаем картинку диалогового окна и создаем ключ "previewImg"
                level1.putExtra("dialogFon", R.drawable.previewbackgroundone);//задаем фон диалогового окна и создаем ключ "dialogFon"
                level1.putExtra("levelDescription", getString(R.string.levelone));//задаем описание уровня и создаем ключ "levelDescription"
                level1.putExtra("dialogFonEnd", R.drawable.previewbackgroundone);//задаем фон даилогового окна в конце уровня и создаем ключ "dialogFonEnd"
                level1.putExtra("levelDescriptionEnd", getString(R.string.leveloneEnd));//задаем текст диалогового окна в конце уровня и создаем ключ "levelDescriptionEnd"
                level1.putExtra("btn_back_style", R.drawable.button_stroke_white_press_blue);//задаем стиль кнопки "назад" и создаем ключ "btn_back_style"
                level1.putExtra("btn_back_text_color", getColor(R.color.white));//задаем цвет текста кнопки "назад" и создаем ключ "btn_back_text_color"
                level1.putExtra("arrayElementsCount", 10);//задаем размер массива и создаем ключ "arrayElementsCount"
                level1.putExtra("img", array.images1);//задаем массив картинок и создаем ключ "img"
                level1.putExtra("text", array.texts1);//задаем массив текста подписей и создаем ключ "text"
                level1.putExtra("L", array.strong1);//задаем массив сравнений и создаем ключ "L"
                level1.putExtra("preferencesDefault", 1); //присваиваем в настройках уровень по умолчанию создаем ключ "preferencesDefault"
                level1.putExtra("preferencesLevel", 1); //сравниваем с текущим уровнем и создаем ключ "preferencesLevel"
                level1.putExtra("preferencesValue", 2); //присваимваем значение [текущий уровень + 1] и создаем ключ "preferencesValue"
                startActivity(level1);
                finish();
                break;
            case R.id.textView2://2 уровень
                try {
                    if (level >= 2) {
                        Intent level2 = new Intent(GameLevels.this, Levels.class);
                        level2.putExtra("text_levels", getString(R.string.level2));
                        level2.putExtra("text_color", getColor(R.color.white));
                        level2.putExtra("background", R.drawable.level1);
                        level2.putExtra("previewImg", R.drawable.previewimgtwo);
                        level2.putExtra("dialogFon", R.drawable.previewbackgroundone);
                        level2.putExtra("levelDescription", getString(R.string.leveltwo));
                        level2.putExtra("dialogFonEnd", R.drawable.previewbackgroundone);
                        level2.putExtra("levelDescriptionEnd", getString(R.string.leveltwoEnd));
                        level2.putExtra("btn_back_style", R.drawable.button_stroke_white_press_blue);
                        level2.putExtra("btn_back_text_color", getColor(R.color.white));
                        level2.putExtra("arrayElementsCount", 10);
                        level2.putExtra("img", array.images2);
                        level2.putExtra("text", array.texts2);
                        level2.putExtra("L", array.strong2);
                        level2.putExtra("preferencesDefault", 1); //присваиваем в настройках уровень по умолчанию
                        level2.putExtra("preferencesLevel", 2); //сравниваем с текущим уровнем
                        level2.putExtra("preferencesValue", 3); //присваимваем значение [текущий уровень + 1]
                        startActivity(level2);
                        finish();
                    } else {
                        continueToast = Toast.makeText(getBaseContext(), R.string.toastMsgNotPassed, Toast.LENGTH_SHORT);
                        continueToast.show();
                    }
                } catch (Exception e) {
                }
                break;
            case R.id.textView3://3 уровень
                try {
                    if (level >= 3) {
                        Intent level3 = new Intent(GameLevels.this, Levels.class);
                        level3.putExtra("text_levels", getString(R.string.level3));
                        level3.putExtra("text_color", getColor(R.color.black95));
                        level3.putExtra("background", R.drawable.level3);
                        level3.putExtra("previewImg", R.drawable.previewimg3);
                        level3.putExtra("dialogFon", R.drawable.previewbackground3);
                        level3.putExtra("levelDescription", getString(R.string.levelthree));
                        level3.putExtra("dialogFonEnd", R.drawable.previewbackground3);
                        level3.putExtra("levelDescriptionEnd", getString(R.string.levelthreeEnd));
                        level3.putExtra("btn_back_style", R.drawable.button_stroke_black95_press_white);
                        level3.putExtra("btn_back_text_color", getColor(R.color.black95));
                        level3.putExtra("arrayElementsCount", 21);
                        level3.putExtra("img", array.images3);
                        level3.putExtra("text", array.texts3);
                        level3.putExtra("L", array.strong3);
                        level3.putExtra("preferencesDefault", 1); //присваиваем в настройках уровень по умолчанию
                        level3.putExtra("preferencesLevel", 3); //текущий уровень
                        level3.putExtra("preferencesValue", 4); //присваимваем значение [текущий уровень + 1]
                        startActivity(level3);
                        finish();

                    } else {
                        continueToast = Toast.makeText(getBaseContext(), R.string.toastMsgNotPassed, Toast.LENGTH_SHORT);
                        continueToast.show();
                    }
                } catch (Exception e) {
                }
                break;
            case R.id.textView4://4 уровень
                try {
                    if (level >= 4) {
                        Intent level4 = new Intent(GameLevels.this, Levels.class);
                        level4.putExtra("text_levels", getString(R.string.level4));
                        level4.putExtra("text_color", getColor(R.color.white));
                        level4.putExtra("background", R.drawable.level4);
                        level4.putExtra("previewImg", R.drawable.previewimg4);
                        level4.putExtra("dialogFon", R.drawable.previewbackground4);
                        level4.putExtra("levelDescription", getString(R.string.levelfour));
                        level4.putExtra("dialogFonEnd", R.drawable.previewbackground4);
                        level4.putExtra("levelDescriptionEnd", getString(R.string.levelfourEnd));
                        level4.putExtra("btn_back_style", R.drawable.button_stroke_white_press_blue);
                        level4.putExtra("btn_back_text_color", getColor(R.color.white));
                        level4.putExtra("arrayElementsCount", 10);
                        level4.putExtra("img", array.images4);
                        level4.putExtra("text", array.texts4);
                        level4.putExtra("L", array.strong4);
                        level4.putExtra("preferencesDefault", 1); //присваиваем в настройках уровень по умолчанию
                        level4.putExtra("preferencesLevel", 4); //сравниваем с текущим уровнем
                        level4.putExtra("preferencesValue", 5); //присваимваем значение [текущий уровень + 1]
                        startActivity(level4);
                        finish();
                    } else {
                        continueToast = Toast.makeText(getBaseContext(), R.string.toastMsgNotPassed, Toast.LENGTH_SHORT);
                        continueToast.show();
                    }
                } catch (Exception e) {
                }
                break;
        }
    }

    //перепрограмируем софт-кнопку "назад"
    @Override
    public void onBackPressed() {
        try {
            Intent intent = new Intent(GameLevels.this, MainActivity.class);
            startActivity(intent);
            finish();
        } catch (Exception e) {
        }
    }
}
`






# Код шаблонной активности для уровней, наполняемой данными Levels.class
## В нем с помощью метода getExtra() метода getIntent() мы получаем значения из предыдущей активности


`
{

import android.annotation.SuppressLint;
import android.app.Dialog;
import android.content.Intent;
import android.content.SharedPreferences;
import android.graphics.Bitmap;
import android.graphics.BitmapFactory;
import android.graphics.Color;
import android.graphics.drawable.ColorDrawable;
import android.os.Bundle;
import android.view.MotionEvent;
import android.view.View;
import android.view.Window;
import android.view.WindowManager;
import android.view.animation.Animation;
import android.view.animation.AnimationUtils;
import android.widget.Button;
import android.widget.ImageView;
import android.widget.LinearLayout;
import android.widget.TextView;

import androidx.appcompat.app.AppCompatActivity;

import java.util.Random;

public class Levels extends AppCompatActivity {

    Dialog dialog;
    Dialog dialogEnd;
    public int numLeft;
    public int numRight;
    Array array = new Array(); //создали новый объект из класса Array
    Random random = new Random(); //Для генерации случайных чисел
    public int count = 0;
    int[] l;

    @SuppressLint({"ResourceAsColor", "ClickableViewAccessibility"})
    @Override
    protected void onCreate(final Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.universal);

        //создаем переменную text_levels
        TextView text_levels = findViewById(R.id.text_levels);
        text_levels.setText(getIntent().getExtras().getString("text_levels"));//устанавливаем текст уровня; с помощью методов getIntent().getExtras() получаем значение  параметра по ключу "text_levels"
        text_levels.setTextColor(getIntent().getExtras().getInt("text_color"));//устанавливаем цвет текст уровня; с помощью методов getIntent().getExtras() получаем значение параметра по ключу "text_color"

        final ImageView img_left = findViewById(R.id.img_left);
        img_left.setClipToOutline(true);
        final ImageView img_right = findViewById(R.id.img_right);
        img_right.setClipToOutline(true);

        final TextView text_left = findViewById(R.id.text_left);
        final TextView text_right = findViewById(R.id.text_right);

        Window w = getWindow();
        w.setFlags(WindowManager.LayoutParams.FLAG_LAYOUT_NO_LIMITS, WindowManager.LayoutParams.FLAG_LAYOUT_NO_LIMITS);

        ImageView background = findViewById(R.id.background);
        background.setImageResource(getIntent().getExtras().getInt("background"));//устанавливаем фон уровня; с помощью методов getIntent().getExtras() получаем значение по ключу "background"


        //вызов диалогового окна
        dialog = new Dialog(this); //создаем новое диалоговое окно
        dialog.requestWindowFeature(Window.FEATURE_NO_TITLE);//скрываем заголовок
        dialog.setContentView(R.layout.previewdialog);
        dialog.getWindow().setBackgroundDrawable(new ColorDrawable(Color.TRANSPARENT));//прозрачный фон окна
        dialog.setCancelable(false);


        //устанавливаем картинку в диалоговое окно
        ImageView previewimg = dialog.findViewById(R.id.previewimg);
        previewimg.setImageResource(getIntent().getExtras().getInt("previewImg"));//устанавливаем картинку диалогового окна; с помощью методов getIntent().getExtras() получаем значение по ключу "previewImg"

        //фон диалогового окна
        LinearLayout dialogfon = dialog.findViewById(R.id.dialogfon);
        dialogfon.setBackgroundResource(getIntent().getExtras().getInt("dialogFon"));//устанавливаем фон диалогового окна; с помощью методов getIntent().getExtras() получаем значение по ключу "dialogFon"

        //устанавливаем описание задания
        TextView textdecription = dialog.findViewById(R.id.textdescription);
        textdecription.setText(getIntent().getExtras().getString("levelDescription"));//устанавливаем описание уровня; с помощью методов getIntent().getExtras() получаем значение по ключу "levelDescription"


        //кнопка закрытия диалогового окна
        TextView btnclose = dialog.findViewById(R.id.btnclose);
        btnclose.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                try {
                    Intent intent = new Intent(Levels.this, GameLevels.class);
                    startActivity(intent);
                    finish();
                } catch (Exception e) {
                }
                dialog.dismiss();
            }
        });
        Button btncontinue = dialog.findViewById(R.id.btncontiue);
        btncontinue.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                dialog.dismiss();

            }
        });

        dialog.show();
        //_____________________________________
        //вызов диалогового окна в конце игры
        dialogEnd = new Dialog(this); //создаем новое диалоговое окно
        dialogEnd.requestWindowFeature(Window.FEATURE_NO_TITLE);//скрываем заголовок
        dialogEnd.setContentView(R.layout.dialogend);
        dialogEnd.getWindow().setBackgroundDrawable(new ColorDrawable(Color.TRANSPARENT));//прозрачный фон окна
        dialogEnd.getWindow().setLayout(WindowManager.LayoutParams.MATCH_PARENT,
                WindowManager.LayoutParams.MATCH_PARENT);
        dialogEnd.setCancelable(false);

        LinearLayout dialogfonEnd = dialogEnd.findViewById(R.id.dialogfon);
        dialogfonEnd.setBackgroundResource(getIntent().getExtras().getInt("dialogFon"));//устанавливаем фон диалогового окна; с помощью методов getIntent().getExtras() получаем значение по ключу "dialogFon"

        //факт
        TextView textdescriptionEnd = dialogEnd.findViewById(R.id.textdescriptionend);
        textdescriptionEnd.setText(getIntent().getExtras().getString("levelDescriptionEnd"));//устанавливаем описание уровня; с помощью методов getIntent().getExtras() получаем значение по ключу "levelDescriptionEnd"


        Button btncontinue2 = dialogEnd.findViewById(R.id.btncontiue);
        btncontinue2.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {


                try {
                    Intent intent = new Intent(Levels.this, GameLevels.class);
                    startActivity(intent);
                    finish();
                } catch (Exception e) {

                }

                dialogEnd.dismiss();

            }
        });

        //_____________________________________

        Button btn_back = findViewById(R.id.button_back);
        btn_back.setBackgroundResource(getIntent().getExtras().getInt("btn_back_style"));//устанавливаем стиль кнопки "назад"; с помощью методов getIntent().getExtras() получаем значение по ключу "btn_back_style"
        btn_back.setTextColor(getIntent().getExtras().getInt("btn_back_text_color"));//устанавливаем цвет текста кнопки "назад"; с помощью методов getIntent().getExtras() получаем значение по ключу "btn_back_text_color"
        btn_back.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                try {
                    Intent intent = new Intent(Levels.this, GameLevels.class);
                    startActivity(intent);
                    finish();
                } catch (Exception e) {
                }
            }
        });

        //массив для прогресса
        final int[] progress = {
                R.id.point1, R.id.point2, R.id.point3, R.id.point4, R.id.point5, R.id.point6,
                R.id.point7, R.id.point8, R.id.point9, R.id.point10, R.id.point11, R.id.point12,
                R.id.point13, R.id.point14, R.id.point15, R.id.point16, R.id.point17, R.id.point18,
                R.id.point19, R.id.point20,
        };

        //подключаем анимацию
        final Animation a = AnimationUtils.loadAnimation(Levels.this, R.anim.alpha);

        //генерируем числа и вытаскиваем картинки


        numLeft = random.nextInt(getIntent().getExtras().getInt("arrayElementsCount"));//устанавливаем размер массива; с помощью методов getIntent().getExtras() получаем значение по ключу "arrayElementsCount"
        img_left.setImageResource(getIntent().getExtras().getIntArray("img")[numLeft]);//устанавливаем массив картинок; с помощью методов getIntent().getExtras() получаем значение по ключу "img", т.к. массивы для каждого уровня разные
        text_left.setText(getIntent().getExtras().getIntArray("text")[numLeft]);//устанавливаем массив текста подписей; с помощью методов getIntent().getExtras() получаем значение по ключу "text", т.к. массивы для каждого уровня разные
        text_left.setTextColor(getIntent().getExtras().getInt("text_color"));//устанавливаем цвет текст подписей; с помощью методов getIntent().getExtras() получаем значение параметра по ключу "text_color"

        numRight = random.nextInt(getIntent().getExtras().getInt("arrayElementsCount"));//устанавливаем размер массива; с помощью методов getIntent().getExtras() получаем значение по ключу "arrayElementsCount"

        //для каждого уровня был создан массив strong, потому что иначе реализовать сравнение, подходящее под абсолютно любое задание не получилось
        l = getIntent().getExtras().getIntArray("L"); //устанавливаем массив сравнения; с помощью методов getIntent().getExtras() получаем значение по ключу "L"

        //цикл с предусловием, проверяющий равенство чисел

        while (l[numLeft] == l[numRight]) { //сравнение происходит путем взятия [numLeft] и [numRight] элементов массива l (он же array.strong) для текущего уровня
            numRight = random.nextInt(getIntent().getExtras().getInt("arrayElementsCount"));//устанавливаем размер массива; с помощью методов getIntent().getExtras() получаем значение по ключу "arrayElementsCount"
        }

        img_right.setImageResource(getIntent().getExtras().getIntArray("img")[numRight]);//устанавливаем массив картинок; с помощью методов getIntent().getExtras() получаем значение по ключу "img", т.к. массивы для каждого уровня разные
        text_right.setText(getIntent().getExtras().getIntArray("text")[numRight]);//устанавливаем массив текста подписей; с помощью методов getIntent().getExtras() получаем значение по ключу "text", т.к. массивы для каждого уровня разные
        text_right.setTextColor(getIntent().getExtras().getInt("text_color"));//устанавливаем цвет текст подписей; с помощью методов getIntent().getExtras() получаем значение параметра по ключу "text_color"

        //обрабатываем нажатие на левую картинку
        img_left.setOnTouchListener(new View.OnTouchListener() {
            @Override
            public boolean onTouch(View v, MotionEvent event) {
                if (event.getAction() == MotionEvent.ACTION_DOWN) {
                    //коснулся
                    img_right.setEnabled(false); //блокируем от нажатия вторую картинку
                    if (l[numLeft] > l[numRight]) {
                        img_left.setImageResource(R.drawable.img_true);
                    } else {
                        img_left.setImageResource(R.drawable.img_false);
                    }
                } else if (event.getAction() == MotionEvent.ACTION_UP) {
                    //отпустил
                    if (l[numLeft] > l[numRight]) {
                        if (count < 20) {
                            count++;
                        }

                        //закрашиваем прогресс серым цветом
                        for (int i = 0; i < 20; i++) {
                            TextView tv = findViewById(progress[i]);
                            tv.setBackgroundResource(R.drawable.style_points);
                        }

                        //определяем правильные и закрашиваем зеленым
                        for (int i = 0; i < count; i++) {
                            TextView tv = findViewById(progress[i]);
                            tv.setBackgroundResource(R.drawable.style_points_green);
                        }

                    } else {
                        if (count > 0) {
                            if (count == 1) {
                                count = 0;
                            } else {
                                count = count - 2;


                            }
                        }
                        //закрашиваем прогресс серым цветом
                        for (int i = 0; i < 19; i++) {
                            TextView tv = findViewById(progress[i]);
                            tv.setBackgroundResource(R.drawable.style_points);
                        }

                        //определяем правильные и закрашиваем зеленым
                        for (int i = 0; i < count; i++) {
                            TextView tv = findViewById(progress[i]);
                            tv.setBackgroundResource(R.drawable.style_points_green);
                        }

                    }
                    if (count == 20) {
                        MainActivity.showInterstitial();
                        SharedPreferences save = getSharedPreferences("Save", MODE_PRIVATE);
                        final int level = save.getInt("Level", getIntent().getExtras().getInt("preferencesDefault"));//устанавливаем стандартное значение для сохранения прогресса; с помощью методов getIntent().getExtras() получаем значение параметра по ключу "preferencesDefault"
                        if (level > getIntent().getExtras().getInt("preferencesLevel")) {//сравниваем прогресс с номером текущего уровня; с помощью методов getIntent().getExtras() получаем значение параметра по ключу "preferencesLevel"
                        } else {
                            SharedPreferences.Editor editor = save.edit();
                            editor.putInt("Level", getIntent().getExtras().getInt("preferencesValue"));//устанавливаем новый прогресс игры; с помощью методов getIntent().getExtras() получаем значение параметра по ключу "preferencesValue"
                            editor.commit();
                        }
                        dialogEnd.show();

                    } else {
                        //генерируем числа и вытаскиваем картинки
                        numLeft = random.nextInt(getIntent().getExtras().getInt("arrayElementsCount"));
                        img_left.setImageResource(getIntent().getExtras().getIntArray("img")[numLeft]);//устанавливаем массив картинок; с помощью методов getIntent().getExtras() получаем значение по ключу "img", т.к. массивы для каждого уровня разные
                        img_left.startAnimation(a);
                        text_left.setText(getIntent().getExtras().getIntArray("text")[numLeft]);//устанавливаем массив текста подписей; с помощью методов getIntent().getExtras() получаем значение по ключу "text", т.к. массивы для каждого уровня разные

                        numRight = random.nextInt(getIntent().getExtras().getInt("arrayElementsCount"));//устанавливаем размер массива; с помощью методов getIntent().getExtras() получаем значение по ключу "arrayElementsCount"
                        //цикл с предусловием, проверяющий равенство чисел
                        while (l[numLeft] == l[numRight]) {
                            numRight = random.nextInt(getIntent().getExtras().getInt("arrayElementsCount"));//устанавливаем размер массива; с помощью методов getIntent().getExtras() получаем значение по ключу "arrayElementsCount"
                        }

                        img_right.setImageResource(getIntent().getExtras().getIntArray("img")[numRight]);//устанавливаем массив картинок; с помощью методов getIntent().getExtras() получаем значение по ключу "img", т.к. массивы для каждого уровня разные
                        img_right.startAnimation(a);
                        text_right.setText(getIntent().getExtras().getIntArray("text")[numRight]);//устанавливаем массив текста подписей; с помощью методов getIntent().getExtras() получаем значение по ключу "text", т.к. массивы для каждого уровня разные

                        img_right.setEnabled(true);
                    }

                }


                return true;
            }
        });


        //обрабатываем нажатие на правую картинку
        img_right.setOnTouchListener(new View.OnTouchListener() {
            @Override
            public boolean onTouch(View v, MotionEvent event) {
                if (event.getAction() == MotionEvent.ACTION_DOWN) {
                    //коснулся
                    img_left.setEnabled(false); //блокируем от нажатия вторую картинку
                    if (l[numLeft] < l[numRight]) {
                        img_right.setImageResource(R.drawable.img_true);
                    } else {
                        img_right.setImageResource(R.drawable.img_false);
                    }
                } else if (event.getAction() == MotionEvent.ACTION_UP) {
                    //отпустил
                    if (l[numLeft] < l[numRight]) {
                        if (count < 20) {
                            count++;
                        }

                        //закрашиваем прогресс серым цветом
                        for (int i = 0; i < 20; i++) {
                            TextView tv = findViewById(progress[i]);
                            tv.setBackgroundResource(R.drawable.style_points);
                        }

                        //определяем правильные и закрашиваем зеленым
                        for (int i = 0; i < count; i++) {
                            TextView tv = findViewById(progress[i]);
                            tv.setBackgroundResource(R.drawable.style_points_green);
                        }

                    } else {
                        if (count > 0) {
                            if (count == 1) {
                                count = 0;
                            } else {
                                count = count - 2;


                            }
                        }
                        //закрашиваем прогресс серым цветом
                        for (int i = 0; i < 19; i++) {
                            TextView tv = findViewById(progress[i]);
                            tv.setBackgroundResource(R.drawable.style_points);
                        }

                        //определяем правильные и закрашиваем зеленым
                        for (int i = 0; i < count; i++) {
                            TextView tv = findViewById(progress[i]);
                            tv.setBackgroundResource(R.drawable.style_points_green);
                        }

                    }
                    if (count == 20) {
                        MainActivity.showInterstitial();
                        SharedPreferences save = getSharedPreferences("Save", MODE_PRIVATE);
                        final int level = save.getInt("Level", getIntent().getExtras().getInt("preferencesDefault"));//устанавливаем стандартное значение для сохранения прогресса; с помощью методов getIntent().getExtras() получаем значение параметра по ключу "preferencesDefault"
                        if (level > getIntent().getExtras().getInt("preferencesLevel")) {//сравниваем прогресс с номером текущего уровня; с помощью методов getIntent().getExtras() получаем значение параметра по ключу "preferencesLevel"
                        } else {
                            SharedPreferences.Editor editor = save.edit();
                            editor.putInt("Level", getIntent().getExtras().getInt("preferencesValue"));//устанавливаем новый прогресс игры; с помощью методов getIntent().getExtras() получаем значение параметра по ключу "preferencesValue"
                            editor.commit();
                        }
                        dialogEnd.show();

                    } else {
                        //генерируем числа и вытаскиваем картинки
                        numLeft = random.nextInt(getIntent().getExtras().getInt("arrayElementsCount"));
                        img_left.setImageResource(getIntent().getExtras().getIntArray("img")[numLeft]);//устанавливаем массив картинок; с помощью методов getIntent().getExtras() получаем значение по ключу "img", т.к. массивы для каждого уровня разные
                        img_left.startAnimation(a);
                        text_left.setText(getIntent().getExtras().getIntArray("text")[numLeft]);//устанавливаем массив текста подписей; с помощью методов getIntent().getExtras() получаем значение по ключу "text", т.к. массивы для каждого уровня разные

                        numRight = random.nextInt(getIntent().getExtras().getInt("arrayElementsCount"));//устанавливаем размер массива; с помощью методов getIntent().getExtras() получаем значение по ключу "arrayElementsCount"
                        //цикл с предусловием, проверяющий равенство чисел
                        while (l[numLeft] == l[numRight]) {
                            numRight = random.nextInt(getIntent().getExtras().getInt("arrayElementsCount"));//устанавливаем размер массива; с помощью методов getIntent().getExtras() получаем значение по ключу "arrayElementsCount"
                        }

                        img_right.setImageResource(getIntent().getExtras().getIntArray("img")[numRight]);//устанавливаем массив картинок; с помощью методов getIntent().getExtras() получаем значение по ключу "img", т.к. массивы для каждого уровня разные
                        img_right.startAnimation(a);
                        text_right.setText(getIntent().getExtras().getIntArray("text")[numRight]);//устанавливаем массив текста подписей; с помощью методов getIntent().getExtras() получаем значение по ключу "text", т.к. массивы для каждого уровня разные

                        img_left.setEnabled(true);
                    }

                }


                return true;
            }
        });


    }

    //системная кнопка "назад"
    @Override
    public void onBackPressed() {
        try {
            Intent intent = new Intent(Levels.this, GameLevels.class);
            startActivity(intent);
            finish();
        } catch (Exception e) {
        }
    }
}
`