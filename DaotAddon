package com.yourname.daotdual.client;

import net.fabricmc.api.ClientModInitializer;
import net.fabricmc.fabric.api.client.event.lifecycle.v1.ClientTickEvents;
import net.minecraft.client.util.InputUtil;
import net.minecraft.text.Text;
import org.lwjgl.glfw.GLFW;

public class DaotDualClient implements ClientModInitializer {
    private static boolean selectionMode = false;
    private static boolean wasAltPressed = false;
    private static boolean was1Pressed = false;
    private static boolean was2Pressed = false;

    @Override
    public void onInitializeClient() {
        ClientTickEvents.END_CLIENT_TICK.register(client -> {
            if (client.player == null || client.currentScreen != null) return;

            long window = client.getWindow().getHandle();

            // Check current key states
            boolean altPressed = InputUtil.isKeyPressed(window, GLFW.GLFW_KEY_RIGHT_ALT);
            boolean key1Pressed = InputUtil.isKeyPressed(window, GLFW.GLFW_KEY_1);
            boolean key2Pressed = InputUtil.isKeyPressed(window, GLFW.GLFW_KEY_2);

            // Toggle Selection Mode on Right Alt press (edge detection)
            if (altPressed && !wasAltPressed) {
                selectionMode = !selectionMode;
                String status = selectionMode
                        ? "§aShifter Selection: ON §7[1: Attack | 2: Other]"
                        : "§cShifter Selection: OFF";
                client.player.sendMessage(Text.literal(status), true); // true = action bar
            }

            // If Selection Mode is ON, listen for 1 or 2
            if (selectionMode) {
                if (key1Pressed && !was1Pressed) {
                    selectShifter(client, 1);
                } else if (key2Pressed && !was2Pressed) {
                    selectShifter(client, 2);
                }
            }

            // Save states for next tick
            wasAltPressed = altPressed;
            was1Pressed = key1Pressed;
            was2Pressed = key2Pressed;
        });
    }

    private void selectShifter(net.minecraft.client.MinecraftClient client, int slot) {
        // Turn mode off automatically after picking
        selectionMode = false;

        // Send command to server (quickest way for personal/singleplayer use)
        // For full multiplayer support, replace this with a custom C2S packet
        String titan = (slot == 1) ? "attack" : "armored";
        client.player.networkHandler.sendChatCommand("daot shifter set @s " + titan);
        client.player.sendMessage(Text.literal("§6Selected Shifter: §e" + titan), true);
    }
}
