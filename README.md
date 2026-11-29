# HOSTEL_VISITOR_LOG
The Hostel Visitor Log is a program that keeps track of everyone who enters or leaves a hostel. A hostel gets many guests, such as parents, friends and delivery people, and a paper register is slow and easy to get wrong. This project replaces it with a simple digital log. It records who came, whom they met, when they came in and when they left.
/*
 * Hostel Visitor / Guest Log
 * Tracks everyone who enters or leaves the hostel.
 * Data is saved in a binary file so records persist between runs.
 *
 * Compile: gcc hostel_visitor_log.c -o hostel_log
 * Run:     ./hostel_log
 */

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include <ctype.h>

#define MAX_VISITORS 500
#define DATA_FILE    "hostel_log.dat"

typedef struct {
    int    id;
    char   name[50];
    char   phone[15];
    char   purpose[50];
    char   residentName[50];   /* hosteler being visited */
    char   roomNo[10];
    time_t entryTime;
    time_t exitTime;
    int    inside;             /* 1 = still inside, 0 = left */
} Visitor;

Visitor visitorLog[MAX_VISITORS];
int count = 0;
int nextId = 1001;

/* ---------- helpers ---------- */

void readLine(const char *prompt, char *buf, int size) {
    printf("%s", prompt);
    if (fgets(buf, size, stdin) == NULL) {
        buf[0] = '\0';
        return;
    }
    buf[strcspn(buf, "\n")] = '\0';
}

int readInt(const char *prompt) {
    char tmp[20];
    readLine(prompt, tmp, sizeof(tmp));
    return atoi(tmp);
}

void formatTime(time_t t, char *out, int size) {
    if (t == 0) {
        strncpy(out, "--", size);
        out[size - 1] = '\0';
        return;
    }
    struct tm *tm_info = localtime(&t);
    strftime(out, size, "%d-%m-%Y %H:%M:%S", tm_info);
}

int validPhone(const char *p) {
    int len = (int)strlen(p);
    if (len < 7 || len > 14) return 0;
    for (int i = 0; i < len; i++)
        if (!isdigit((unsigned char)p[i])) return 0;
    return 1;
}

int containsIgnoreCase(const char *text, const char *key) {
    char a[100], b[100];
    int i;
    for (i = 0; text[i] && i < 99; i++) a[i] = tolower((unsigned char)text[i]);
    a[i] = '\0';
    for (i = 0; key[i] && i < 99; i++) b[i] = tolower((unsigned char)key[i]);
    b[i] = '\0';
    return strstr(a, b) != NULL;
}

/* ---------- file handling ---------- */

void loadData(void) {
    FILE *fp = fopen(DATA_FILE, "rb");
    if (!fp) return;
    fread(&count, sizeof(int), 1, fp);
    fread(&nextId, sizeof(int), 1, fp);
    fread(visitorLog, sizeof(Visitor), count, fp);
    fclose(fp);
}

void saveData(void) {
    FILE *fp = fopen(DATA_FILE, "wb");
    if (!fp) {
        printf("Error: could not save data!\n");
        return;
    }
    fwrite(&count, sizeof(int), 1, fp);
    fwrite(&nextId, sizeof(int), 1, fp);
    fwrite(visitorLog, sizeof(Visitor), count, fp);
    fclose(fp);
}

/* ---------- display ---------- */

void printHeader(void) {
    printf("\n%-6s %-18s %-12s %-16s %-6s %-20s %-20s %-7s\n",
           "ID", "Visitor", "Phone", "Visiting", "Room",
           "Entry Time", "Exit Time", "Status");
    printf("--------------------------------------------------------------"
           "--------------------------------------------\n");
}

void printVisitor(const Visitor *v) {
    char in[25], out[25];
    formatTime(v->entryTime, in, sizeof(in));
    formatTime(v->exitTime, out, sizeof(out));
    printf("%-6d %-18.18s %-12s %-16.16s %-6s %-20s %-20s %-7s\n",
           v->id, v->name, v->phone, v->residentName, v->roomNo,
           in, out, v->inside ? "INSIDE" : "LEFT");
}

void displayAll(void) {
    if (count == 0) {
        printf("\nNo records found.\n");
        return;
    }
    printHeader();
    for (int i = 0; i < count; i++) printVisitor(&visitorLog[i]);
}

void displayInside(void) {
    int found = 0;
    for (int i = 0; i < count; i++) {
        if (visitorLog[i].inside) {
            if (!found) printHeader();
            printVisitor(&visitorLog[i]);
            found = 1;
        }
    }
    if (!found) printf("\nNo visitors are currently inside the hostel.\n");
}

/* ---------- core operations ---------- */

void addEntry(void) {
    if (count >= MAX_VISITORS) {
        printf("Log is full!\n");
        return;
    }
    Visitor v;
    memset(&v, 0, sizeof(v));

    readLine("Visitor name        : ", v.name, sizeof(v.name));
    if (strlen(v.name) == 0) {
        printf("Name cannot be empty.\n");
        return;
    }
    readLine("Phone number        : ", v.phone, sizeof(v.phone));
    if (!validPhone(v.phone)) {
        printf("Invalid phone number (7-14 digits only).\n");
        return;
    }
    readLine("Purpose of visit    : ", v.purpose, sizeof(v.purpose));
    readLine("Resident to meet    : ", v.residentName, sizeof(v.residentName));
    readLine("Room number         : ", v.roomNo, sizeof(v.roomNo));

    v.id = nextId++;
    v.entryTime = time(NULL);
    v.exitTime = 0;
    v.inside = 1;

    visitorLog[count++] = v;
    saveData();
    printf("\nEntry recorded. Visitor ID: %d\n", v.id);
}

void recordExit(void) {
    int id = readInt("Enter Visitor ID to check out: ");
    for (int i = 0; i < count; i++) {
        if (visitorLog[i].id == id) {
            if (!visitorLog[i].inside) {
                printf("This visitor has already left.\n");
                return;
            }
            visitorLog[i].exitTime = time(NULL);
            visitorLog[i].inside = 0;
            saveData();

            double mins = difftime(visitorLog[i].exitTime, visitorLog[i].entryTime) / 60.0;
            printf("\nExit recorded for %s. Duration of stay: %.1f minutes.\n",
                   visitorLog[i].name, mins);
            return;
        }
    }
    printf("No visitor found with ID %d.\n", id);
}

void searchVisitor(void) {
    char key[50];
    readLine("Search by visitor name or resident name: ", key, sizeof(key));
    int found = 0;
    for (int i = 0; i < count; i++) {
        if (containsIgnoreCase(visitorLog[i].name, key) ||
            containsIgnoreCase(visitorLog[i].residentName, key)) {
            if (!found) printHeader();
            printVisitor(&visitorLog[i]);
            found = 1;
        }
    }
    if (!found) printf("\nNo matching records.\n");
}

void summary(void) {
    int inside = 0;
    for (int i = 0; i < count; i++)
        if (visitorLog[i].inside) inside++;
    printf("\nTotal visitors logged : %d\n", count);
    printf("Currently inside      : %d\n", inside);
    printf("Already left          : %d\n", count - inside);
}

/* ---------- main ---------- */

int main(void) {
    loadData();
    int choice;

    do {
        printf("\n===== HOSTEL VISITOR LOG =====\n");
        printf("1. Record visitor entry\n");
        printf("2. Record visitor exit\n");
        printf("3. View all records\n");
        printf("4. View visitors currently inside\n");
        printf("5. Search visitor / resident\n");
        printf("6. Summary\n");
        printf("0. Exit\n");
        choice = readInt("Enter choice: ");

        switch (choice) {
            case 1: addEntry();      break;
            case 2: recordExit();    break;
            case 3: displayAll();    break;
            case 4: displayInside(); break;
            case 5: searchVisitor(); break;
            case 6: summary();       break;
            case 0: printf("Goodbye!\n"); break;
            default: printf("Invalid choice, try again.\n");
        }
    } while (choice != 0);

    return 0;
}
