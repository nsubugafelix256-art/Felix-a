# Felix-a
New AI video image generator 

package com.felixai.app

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

private val bg = Color(0xFF090711)
private val panel = Color(0xFF181326)
private val purple = Color(0xFF9333FF)
private val violet = Color(0xFFC39BFF)
private val white = Color(0xFFF9F7FF)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { FelixProApp() }
    }
}

@Composable
fun FelixProApp() {
    var tab by remember { mutableStateOf("Home") }
    var tool by remember { mutableStateOf("AI Image Studio") }
    var prompt by remember { mutableStateOf("") }
    var premium by remember { mutableStateOf(false) }
    var payment by remember { mutableStateOf(false) }
    var notice by remember { mutableStateOf("") }

    MaterialTheme(
        colorScheme = darkColorScheme(
            primary = purple,
            background = bg,
            surface = panel
        )
    ) {
        Scaffold(
            containerColor = bg,
            bottomBar = {
                NavigationBar(containerColor = panel) {
                    listOf("Home", "Create", "Library", "Profile").forEach {
                        NavigationBarItem(
                            selected = tab == it,
                            onClick = { tab = it },
                            icon = {
                                Text(
                                    when (it) {
                                        "Home" -> "⌂"
                                        "Create" -> "✦"
                                        "Library" -> "▤"
                                        else -> "◉"
                                    },
                                    fontSize = 21.sp
                                )
                            },
                            label = { Text(it) },
                            colors = NavigationBarItemDefaults.colors(
                                selectedIconColor = violet,
                                selectedTextColor = violet,
                                indicatorColor = purple.copy(alpha = 0.2f)
                            )
                        )
                    }
                }
            }
        ) { padding ->
            Column(
                Modifier
                    .fillMaxSize()
                    .padding(padding)
                    .verticalScroll(rememberScrollState())
                    .padding(horizontal = 18.dp)
            ) {
                Spacer(Modifier.height(14.dp))

                Row(verticalAlignment = Alignment.CenterVertically) {
                    Column(Modifier.weight(1f)) {
                        Text(
                            "FELIX AI",
                            fontSize = 27.sp,
                            fontWeight = FontWeight.ExtraBold,
                            color = violet
                        )
                        Text(
                            "YOUR AI CREATIVE WORLD",
                            fontSize = 9.sp,
                            color = Color.Gray
                        )
                    }
                    Surface(
                        color = panel,
                        shape = RoundedCornerShape(50)
                    ) {
                        Text(
                            if (premium) "👑 PRO" else "FREE",
                            modifier = Modifier.padding(
                                horizontal = 15.dp,
                                vertical = 9.dp
                            ),
                            color = violet,
                            fontWeight = FontWeight.Bold
                        )
                    }
                }

                Spacer(Modifier.height(24.dp))

                when (tab) {
                    "Home" -> {
                        Box(
                            Modifier
                                .fillMaxWidth()
                                .background(
                                    Brush.linearGradient(
                                        listOf(
                                            Color(0xFF42117D),
                                            Color(0xFF171027),
                                            Color(0xFF28104A)
                                        )
                                    ),
                                    RoundedCornerShape(24.dp)
                                )
                                .padding(22.dp)
                        ) {
                            Column {
                                Text(
                                    "CREATE WITHOUT LIMITS",
                                    color = violet,
                                    fontSize = 11.sp,
                                    fontWeight = FontWeight.Bold
                                )
                                Spacer(Modifier.height(12.dp))
                                Text(
                                    "Imagine it.\nCreate it.",
                                    color = white,
                                    fontSize = 31.sp,
                                    fontWeight = FontWeight.ExtraBold
                                )
                                Spacer(Modifier.height(10.dp))
                                Text(
                                    "Your personal AI studio for images, videos, voice and stories.",
                                    color = Color.LightGray
                                )
                                Spacer(Modifier.height(18.dp))
                                Button(
                                    onClick = { tab = "Create" },
                                    colors = ButtonDefaults.buttonColors(
                                        containerColor = purple
                                    )
                                ) {
                                    Text("START CREATING  →")
                                }
                            }
                        }

                        Spacer(Modifier.height(24.dp))
                        SectionTitle("CREATIVE STUDIO")

                        StudioCard("🎨", "AI Image Studio", "Create stunning images") {
                            tool = "AI Image Studio"
                            tab = "Create"
                        }
                        StudioCard("🎬", "AI Video Studio", "Turn ideas into videos") {
                            tool = "AI Video Studio"
                            tab = "Create"
                        }
                        StudioCard("🎙️", "Voice Studio", "Create AI voice content") {
                            tool = "Voice Studio"
                            tab = "Create"
                        }
                        StudioCard("📖", "AI Story Studio", "Write stories and scripts") {
                            tool = "AI Story Studio"
                            tab = "Create"
                        }

                        Spacer(Modifier.height(20.dp))
                        PremiumPanel { payment = true }
                    }

                    "Create" -> {
                        SectionTitle("AI CREATION WORKSPACE")
                        Text(
                            "Choose your studio",
                            color = Color.LightGray
                        )
                        Spacer(Modifier.height(12.dp))

                        listOf(
                            "AI Image Studio",
                            "AI Video Studio",
                            "Voice Studio",
                            "AI Story Studio"
                        ).forEach {
                            StudioCard("✦", it, "Open creative workspace") {
                                tool = it
                                notice = ""
                            }
                        }

                        Spacer(Modifier.height(15.dp))
                        Text(
                            tool,
                            color = violet,
                            fontSize = 23.sp,
                            fontWeight = FontWeight.Bold
                        )
                        Spacer(Modifier.height(12.dp))

                        OutlinedTextField(
                            value = prompt,
                            onValueChange = { prompt = it },
                            modifier = Modifier.fillMaxWidth(),
                            minLines = 5,
                            label = { Text("Describe your idea") },
                            placeholder = {
                                Text("Write what you want FELIX AI to create...")
                            },
                            shape = RoundedCornerShape(18.dp)
                        )

                        Spacer(Modifier.height(15.dp))
                        Button(
                            onClick = {
                                notice = if (prompt.isBlank()) {
                                    "Please enter your idea first."
                                } else {
                                    "Your prompt is ready. Connect an AI provider to generate your creation."
                                }
                            },
                            modifier = Modifier.fillMaxWidth(),
                            colors = ButtonDefaults.buttonColors(
                                containerColor = purple
                            ),
                            shape = RoundedCornerShape(14.dp)
                        ) {
                            Text("✦  GENERATE WITH AI")
                        }

                        if (notice.isNotEmpty()) {
                            Text(
                                notice,
                                color = violet,
                                modifier = Modifier.padding(top = 12.dp)
                            )
                        }
                    }

                    "Library" -> {
                        SectionTitle("MY CREATIONS")
                        Text(
                            "Your images, videos, voice recordings and stories will appear here once generation and storage are connected.",
                            color = Color.LightGray
                        )
                    }

                    "Profile" -> {
                        SectionTitle("YOUR ACCOUNT")
                        StudioCard(
                            "👤",
                            "Membership",
                            if (premium) "Premium member" else "Free member"
                        ) { payment = true }

                        Spacer(Modifier.height(15.dp))
                        PremiumPanel { payment = true }

                        Spacer(Modifier.height(12.dp))
                        Text(
                            "Payment contact: 0795539403",
                            color = violet
                        )
                    }
                }

                Spacer(Modifier.height(35.dp))
                Text(
                    "FELIX AI PRO • 2026",
                    color = Color.Gray,
                    fontSize = 10.sp,
                    modifier = Modifier.align(Alignment.CenterHorizontally)
                )
                Spacer(Modifier.height(15.dp))
            }
        }

        if (payment) {
            AlertDialog(
                onDismissRequest = { payment = false },
                containerColor = panel,
                title = {
                    Text("FELIX AI PREMIUM 👑", color = violet)
                },
                text = {
                    Column {
                        Text(
                            "UGX 5,000",
                            color = white,
                            fontSize = 29.sp,
                            fontWeight = FontWeight.ExtraBold
                        )
                        Text("Premium membership", color = violet)
                        Spacer(Modifier.height(15.dp))
                        Text("Payment number", color = Color.Gray)
                        Text(
                            "0795539403",
                            color = white,
                            fontSize = 23.sp,
                            fontWeight = FontWeight.Bold
                        )
                        Spacer(Modifier.height(12.dp))
                        Text(
                            "Send UGX 5,000 using your supported payment method. Keep your transaction confirmation and contact the app owner for verification.",
                            color = Color.LightGray
                        )
                        Spacer(Modifier.height(10.dp))
                        Text(
                            "Payment is not automatically verified by this starter app.",
                            color = Color.Yellow,
                            fontSize = 11.sp
                        )
                    }
                },
                confirmButton = {
                    TextButton(onClick = { payment = false }) {
                        Text("CLOSE", color = violet)
                    }
                }
            )
        }
    }
}

@Composable
fun SectionTitle(title: String) {
    Text(
        title,
        color = white,
        fontSize = 20.sp,
        fontWeight = FontWeight.Bold
    )
    Spacer(Modifier.height(13.dp))
}

@Composable
fun StudioCard(
    emoji: String,
    title: String,
    description: String,
    onClick: () -> Unit
) {
    Surface(
        modifier = Modifier
            .fillMaxWidth()
            .padding(vertical = 6.dp)
            .clickable { onClick() },
        color = panel,
        shape = RoundedCornerShape(18.dp)
    ) {
        Row(
            Modifier.padding(17.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Text(emoji, fontSize = 29.sp)
            Spacer(Modifier.width(15.dp))
            Column(Modifier.weight(1f)) {
                Text(
                    title,
                    color = white,
                    fontWeight = FontWeight.Bold,
                    fontSize = 16.sp
                )
                Text(
                    description,
                    color = Color.Gray,
                    fontSize = 12.sp
                )
            }
            Text("›", color = violet, fontSize = 28.sp)
        }
    }
}

@Composable
fun PremiumPanel(onClick: () -> Unit) {
    Surface(
        color = Color(0xFF25113D),
        shape = RoundedCornerShape(22.dp),
        modifier = Modifier.fillMaxWidth()
    ) {
        Column(Modifier.padding(20.dp)) {
            Text(
                "👑 FELIX AI PREMIUM",
                color = violet,
                fontWeight = FontWeight.ExtraBold,
                fontSize = 19.sp
            )
            Spacer(Modifier.height(9.dp))
            Text(
                "UGX 5,000",
                color = white,
                fontSize = 30.sp,
                fontWeight = FontWeight.ExtraBold
            )
            Text("Premium membership", color = Color.LightGray)
            Spacer(Modifier.height(14.dp))
            Text("✦ Premium account status", color = white)
            Text("✦ Access to premium features", color = white)
            Text("✦ Creative studio experience", color = white)
            Spacer(Modifier.height(17.dp))
            Button(
                onClick = onClick,
                modifier = Modifier.fillMaxWidth(),
                colors = ButtonDefaults.buttonColors(
                    containerColor = purple
                ),
                shape = RoundedCornerShape(14.dp)
            ) {
                Text("GET PREMIUM  →")
            }
        }
    }
}
