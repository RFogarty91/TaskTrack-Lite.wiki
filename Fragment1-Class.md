# Fragment1 Class Documentation

## Purpose
The `Fragment1` class defines a modular UI section for displaying layout components in the TaskTrack Lite app.  
It inflates a layout file and handles user interface logic when used within an activity.

## Code
```java
package com.example.fragments;

import androidx.fragment.app.Fragment;
import android.os.Bundle;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;

public class Fragment1 extends Fragment {
    @Override
    public View onCreateView(LayoutInflater inflater,
                             ViewGroup container,
                             Bundle savedInstanceState) {
        return inflater.inflate(R.layout.fragment1, container, false);
    }
}
