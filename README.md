# Suleman AI Studio
AI Video Creator for Mystery Duniya
package com.suleman.aistudio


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
