# Suleman AI Studio
AI Video Creator for Mystery Duniya
package com.suleman.aistudio

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            SulemanAIStudio()
        }
    }
}

@Composable
fun SulemanAIStudio() {
    var selected by remember { mutableStateOf("Home") }

    MaterialTheme {
        Scaffold(
            bottomBar = {
                NavigationBar {
                    listOf("Home", "Create", "Projects", "Settings").forEach {
                        NavigationBarItem(
                            selected = selected == it,
                            onClick = { selected = it },
                            icon = {},
                            label = { Text(it) }
                        )
                    }
                }
            }
        ) { padding ->
            Column(
                modifier = Modifier
                    .fillMaxSize()
                    .padding(padding)
                    .padding(20.dp),
                horizontalAlignment = Alignment.CenterHorizontally
            ) {
                Text(
                    "Suleman AI Studio",
                    fontSize = 27.sp
                )

                Spacer(modifier = Modifier.height(25.dp))

                when (selected) {
                    "Home" -> Text("Welcome to Suleman AI Studio")
                    "Create" -> {
                        Text("AI Video Creator", fontSize = 22.sp)
                        Button(onClick = {}) {
                            Text("Create AI Video")
                        }
                        Button(onClick = {}) {
                            Text("Write AI Script")
                        }
                    }
                    "Projects" -> Text("My Projects")
                    "Settings" -> Text("App Settings")
                }
            }
        }
    }
}
