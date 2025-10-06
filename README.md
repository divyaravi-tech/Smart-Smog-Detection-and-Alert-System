# Smart-Smog-Detection-and-Alert-System
This project simulates an embedded air quality monitoring system that detects smog levels in the environment using a gas or dust sensor.
#include <stdio.h>

int main() {
    int smogLevel; // in AQI (Air Quality Index)
    
    printf("---- SMART SMOG DETECTION AND ALERT SYSTEM ----\n");
    printf("Enter current AQI (Air Quality Index) value: ");
    scanf("%d", &smogLevel);

    printf("\nAnalyzing Air Quality...\n");

    if (smogLevel <= 50) {
        printf("✅ Air Quality: Good\n");
        printf("No smog detected. Environment is clean.\n");
    } 
    else if (smogLevel > 50 && smogLevel <= 100) {
        printf("⚠️ Air Quality: Moderate\n");
        printf("Slight smog present. Sensitive people should be cautious.\n");
    } 
    else if (smogLevel > 100 && smogLevel <= 200) {
        printf("🚨 Air Quality: Unhealthy\n");
        printf("Smog levels rising. Reduce outdoor activities.\n");
    } 
    else if (smogLevel > 200 && smogLevel <= 300) {
        printf("☠️ Air Quality: Very Unhealthy\n");
        printf("Heavy smog detected! Activate air filters and warnings.\n");
    } 
    else {
        printf("💀 Air Quality: Hazardous\n");
        printf("Extreme smog detected! Immediate action required!\n");
    }

    printf("\nSystem Monitoring Complete.\n");
    return 0;
}
