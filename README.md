package com.example.electricitybill;

import android.Manifest;
import android.content.pm.PackageManager;
import android.os.Bundle;
import android.telephony.SmsManager;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;
import androidx.core.app.ActivityCompat;
import androidx.core.content.ContextCompat;

public class MainActivity extends AppCompatActivity {

    private EditText unitsInput, phoneInput;
    private Button calculateBtn, sendSmsBtn;
    private TextView resultText;
    private double billAmount = 0.0;

    private static final int SMS_PERMISSION_CODE = 101;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        unitsInput = findViewById(R.id.unitsInput);
        phoneInput = findViewById(R.id.phoneInput);
        calculateBtn = findViewById(R.id.calculateBtn);
        sendSmsBtn = findViewById(R.id.sendSmsBtn);
        resultText = findViewById(R.id.resultText);

        calculateBtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                calculateBill();
            }
        });

        sendSmsBtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                sendSms();
            }
        });
    }

    private void calculateBill() {
        String unitsStr = unitsInput.getText().toString().trim();
        if (unitsStr.isEmpty()) {
            Toast.makeText(this, "Enter units consumed", Toast.LENGTH_SHORT).show();
            return;
        }

        int units = Integer.parseInt(unitsStr);
        billAmount = computeBill(units);

        resultText.setText("Units: " + units + "\nBill Amount: ₹" + billAmount);
    }

    private double computeBill(int units) {
        double amount = 0;
        if (units <= 100) {
            amount = units * 1.5;
        } else if (units <= 200) {
            amount = (100 * 1.5) + (units - 100) * 2.0;
        } else if (units <= 300) {
            amount = (100 * 1.5) + (100 * 2.0) + (units - 200) * 3.0;
        } else {
            amount = (100 * 1.5) + (100 * 2.0) + (100 * 3.0) + (units - 300) * 5.0;
        }
        return amount;
    }

    private void sendSms() {
        String phoneNumber = phoneInput.getText().toString().trim();
        if (phoneNumber.isEmpty()) {
            Toast.makeText(this, "Enter mobile number", Toast.LENGTH_SHORT).show();
            return;
        }

        if (billAmount == 0.0) {
            Toast.makeText(this, "Calculate bill first", Toast.LENGTH_SHORT).show();
            return;
        }

        if (ContextCompat.checkSelfPermission(this, Manifest.permission.SEND_SMS)
                != PackageManager.PERMISSION_GRANTED) {
            ActivityCompat.requestPermissions(this,
                    new String[]{Manifest.permission.SEND_SMS}, SMS_PERMISSION_CODE);
        } else {
            SmsManager smsManager = SmsManager.getDefault();
            String message = "Your electricity bill is ₹" + billAmount;
            smsManager.sendTextMessage(phoneNumber, null, message, null, null);
            Toast.makeText(this, "SMS Sent!", Toast.LENGTH_SHORT).show();
        }
    }

    @Override
    public void onRequestPermissionsResult(int requestCode,
                                           String[] permissions,
                                           int[] grantResults) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults);
        if (requestCode == SMS_PERMISSION_CODE) {
            if (grantResults.length > 0 && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                sendSms();
            } else {
                Toast.makeText(this, "SMS Permission Denied", Toast.LENGTH_SHORT).show();
            }
        }
    }
}



<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:padding="20dp"
    android:gravity="center"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <TextView
        android:text="Electricity Bill Calculator"
        android:textSize="22sp"
        android:textStyle="bold"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:paddingBottom="20dp"/>

    <EditText
        android:id="@+id/unitsInput"
        android:hint="Enter units consumed"
        android:inputType="number"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:padding="10dp"/>

    <EditText
        android:id="@+id/phoneInput"
        android:hint="Enter mobile number"
        android:inputType="phone"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:padding="10dp"
        android:layout_marginTop="10dp"/>

    <Button
        android:id="@+id/calculateBtn"
        android:text="Calculate Bill"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="20dp"/>

    <Button
        android:id="@+id/sendSmsBtn"
        android:text="Send SMS"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="10dp"/>

    <TextView
        android:id="@+id/resultText"
        android:text="Result will appear here"
        android:textSize="18sp"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:paddingTop="20dp"/>
</LinearLayout>
