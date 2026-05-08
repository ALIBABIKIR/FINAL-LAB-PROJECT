// ============================================================
// SAFE LOCK SYSTEM
// PIC16F877A + LCD + 4x3 Keypad + Relay
// FINAL CORRECTED VERSION
// ============================================================


// ---------------- LCD CONNECTIONS ----------------

sbit LCD_RS at RB0_bit;
sbit LCD_EN at RB1_bit;
sbit LCD_D4 at RB2_bit;
sbit LCD_D5 at RB3_bit;
sbit LCD_D6 at RB4_bit;
sbit LCD_D7 at RB5_bit;

sbit LCD_RS_Direction at TRISB0_bit;
sbit LCD_EN_Direction at TRISB1_bit;
sbit LCD_D4_Direction at TRISB2_bit;
sbit LCD_D5_Direction at TRISB3_bit;
sbit LCD_D6_Direction at TRISB4_bit;
sbit LCD_D7_Direction at TRISB5_bit;


// ---------------- KEYPAD ----------------

char keypadPort at PORTC;


// ---------------- RELAY ----------------

sbit LOCK at RD0_bit;


// ---------------- DEFINES ----------------

#define PIN_LENGTH 4
#define MAX_ATTEMPTS 3
#define XOR_KEY 0x5A


// ---------------- STORED PIN ----------------
// REAL PIN = 1234

unsigned char stored_pin[4] = {
    0x6B,
    0x68,
    0x69,
    0x6E
};


// ---------------- GLOBAL VARIABLES ----------------

unsigned char entered[PIN_LENGTH];

unsigned char attempt_count = 0;


// ============================================================
// ENCRYPTION FUNCTIONS
// ============================================================

unsigned char encrypt_char(unsigned char c) {

    return c ^ XOR_KEY;
}


void encrypt_pin(unsigned char *input,
                 unsigned char *output,
                 unsigned char len) {

    unsigned char i;

    for(i = 0; i < len; i++) {

        output[i] = encrypt_char(input[i]);
    }
}


unsigned char verify_pin(unsigned char *entered_raw) {

    unsigned char i;

    unsigned char encrypted_entry[PIN_LENGTH];

    encrypt_pin(entered_raw,
                encrypted_entry,
                PIN_LENGTH);

    for(i = 0; i < PIN_LENGTH; i++) {

        if(encrypted_entry[i] != stored_pin[i]) {

            return 0;
        }
    }

    return 1;
}


// ============================================================
// CORRECTED KEYPAD FUNCTION
// ============================================================

char read_key() {

    char key = 0;

    while(!key) {

        key = Keypad_Key_Click();
    }

    switch(key) {

        case 1:  return '1';
        case 9:  return '2';
        case 5:  return '3';

        case 2:  return '4';
        case 10: return '5';
        case 6:  return '6';

        case 3:  return '7';
        case 11: return '8';
        case 7:  return '9';

        case 4:  return '*';
        case 12: return '0';
        case 8:  return '#';

        default: return 0;
    }
}


// ============================================================
// OPEN LOCK
// ============================================================

void open_lock() {

    LOCK = 1;

    Lcd_Cmd(_LCD_CLEAR);

    Lcd_Out(1,1," ACCESS OK ");

    Lcd_Out(2,1," DOOR OPEN ");

    Delay_ms(3000);

    LOCK = 0;

    attempt_count = 0;
}


// ============================================================
// DENY ACCESS
// ============================================================

void deny_access() {

    char tries[2];

    Lcd_Cmd(_LCD_CLEAR);

    Lcd_Out(1,1," WRONG PIN ");

    attempt_count++;

    if(attempt_count >= MAX_ATTEMPTS) {

        Lcd_Out(2,1,"SYSTEM LOCKED");

        Delay_ms(10000);

        attempt_count = 0;
    }
    else {

        tries[0] = (MAX_ATTEMPTS - attempt_count) + '0';

        tries[1] = '\0';

        Lcd_Out(2,1,"TRIES LEFT:");

        Lcd_Out(2,13,tries);

        Delay_ms(2000);
    }
}


// ============================================================
// MAIN
// ============================================================

void main() {

    unsigned char i;

    char key;

    char display_buf[16];


    // PORT DIRECTIONS

    TRISC = 0xF0;

    TRISD = 0x00;

    LOCK = 0;


    // INITIALIZE

    Keypad_Init();

    Lcd_Init();

    Lcd_Cmd(_LCD_CLEAR);

    Lcd_Cmd(_LCD_CURSOR_OFF);


    // WELCOME SCREEN

    Lcd_Out(1,1," SECURE SAFE ");

    Lcd_Out(2,1," ENCRYPTED ");

    Delay_ms(2000);


    // MAIN LOOP

    while(1) {

        Lcd_Cmd(_LCD_CLEAR);

        Lcd_Out(1,1,"ENTER PIN:");

        for(i = 0; i < PIN_LENGTH; i++) {

            key = read_key();

            entered[i] = key;

            display_buf[i] = '*';

            display_buf[i+1] = '\0';

            Lcd_Out(2,1,display_buf);
        }


        if(verify_pin(entered)) {

            open_lock();
        }
        else {

            deny_access();
        }
    }
}
