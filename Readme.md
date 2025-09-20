You are a senior C#/.NET MAUI engineer. Create a production-ready .NET MAUI app named FootTherapistIOS. Target iOS (works on Android too). Local-first, offline.

Tech stack

.NET 8, .NET MAUI Single Project, MVVM (CommunityToolkit.Mvvm)

DB: sqlite-net-pcl (+ SQLitePCLRaw.bundle_e_sqlite3). Keep schema simple; add optional SQLCipher later.

Drawing: SkiaSharp.Views.Maui

PDF: QuestPDF (generate to app Documents)

Zip export: System.IO.Compression

Calendar (in-app): simple week/day views

Apple Calendar: EventKit via platform code

Background auto-export: iOS BGTaskScheduler (BGAppRefresh) + on-resume fallback

Data model (sqlite-net)
public class Patient {
  [PrimaryKey] public string Id {get;set;} = Guid.NewGuid().ToString();
  public string Title {get;set;} public string FirstName {get;set;} public string LastName {get;set;}
  public DateTime? Dob {get;set;} public string Sex {get;set;}
  public string Phone {get;set;} public string Email {get;set;}
  public string Address1 {get;set;} public string Address2 {get;set;} public string City {get;set;} public string Postcode {get;set;}
  public string GpName {get;set;} public string GpPractice {get;set;}
  public bool UnderMedicalSupervision {get;set;}
  public string ConditionsJson {get;set;} public string AllergiesJson {get;set;}
  public string ShoeSize {get;set;} public double? HeightCm {get;set;} public double? WeightKg {get;set;}
  public string GeneralConstitution {get;set;} // Lean/Medium/Heavy
  public string ExternalAppearanceNotes {get;set;} public string FundamentalWeaknesses {get;set;}
  public string AppliancesAdvised {get;set;} public DateTime? ConsentSignedUtc {get;set;}
  public DateTime CreatedUtc {get;set;} = DateTime.UtcNow; public DateTime UpdatedUtc {get;set;} = DateTime.UtcNow;
  public bool Archived {get;set;}
}
public class Session {
  [PrimaryKey] public string Id {get;set;} = Guid.NewGuid().ToString();
  [Indexed] public string PatientId {get;set;}
  public DateTime DateUtc {get;set;} = DateTime.UtcNow;
  public string TreatmentSummary {get;set;} public string ChemicalsJson {get;set;}
  public string Notes {get;set;} public int FeePence {get;set;} public bool Paid {get;set;}
  public string ClinicianInitials {get;set;}
  public string AttachmentsJson {get;set;} // [{type,path,caption}]
}
public class Appointment {
  [PrimaryKey] public string Id {get;set;} = Guid.NewGuid().ToString();
  public string PatientId {get;set;} // nullable okay
  public string Title {get;set;} public DateTime StartUtc {get;set;} public DateTime EndUtc {get;set;}
  public string Location {get;set;} public string Notes {get;set;}
  public string Status {get;set;} // Tentative/Booked/Completed/NoShow/Cancelled
  public int? ReminderMinutesBefore {get;set;}
  public string ExternalEventId {get;set;} // EventKit id if mirrored
}
public class Drawing {
  [PrimaryKey] public string Id {get;set;} = Guid.NewGuid().ToString();
  [Indexed] public string PatientId {get;set;}
  public DateTime CreatedUtc {get;set;} = DateTime.UtcNow;
  public string Kind {get;set;} // LeftSide, RightSide, PlantarL, PlantarR, DorsalL, DorsalR
  public string StrokesJson {get;set;} // vector strokes
  public string PreviewPngPath {get;set;}
}

Project structure
/FootTherapistIOS
  /Models (entities above)
  /Services (DataService, PdfService, ExportService, CalendarService, AppleCalendarService.iOS, BackgroundService.iOS)
  /ViewModels (PatientsVM, PatientDetailVM, SessionEditVM, CalendarVM, DrawingVM, SettingsVM)
  /Views (PatientsPage, PatientDetailPage, SessionEditPage, CalendarPage, DrawingPage, SettingsPage)
  /Resources/Raw (foot templates png/svg)

Services (implement fully)
DataService (sqlite)

Singleton SQLiteAsyncConnection.

Create tables on first run.

CRUD helpers: AddPatient, UpdatePatient, GetPatient(id), SearchPatients(q), AddSession, GetSessionsForPatient, UpsertAppointment, GetAppointmentsInRange, AddDrawing…

Path: FileSystem.AppDataDirectory/foottherapist.db3.

PdfService (QuestPDF)

GeneratePatientCardPdf(patientId) → A4 front (fields + drawings thumbnails in the 6 slots).

GenerateLedgerPdf(patientId) → A4 back (table: Date | Treatment | Fee | Initials) with pagination.

Save to FileSystem.AppDataDirectory/pdfs/{patientLastName}_{yyyyMMdd}.pdf and return path.

ExportService

ExportPatientBundle(patientId) → create temp folder, dump:

patient.json, sessions.json, appointments.json, drawings (strokes.json + preview PNGs), PDFs from PdfService.

Zip to exports/patient_{id}_{yyyyMMdd}.zip, return path.

ExportFullBackup() → zip database + all files.

Retention: keep last 14 backups; delete older.

CalendarService (in-app)

Observable collection of appointments; week/day view helpers.

Create/edit/delete appointments; if mirror enabled, call AppleCalendarService.

AppleCalendarService (iOS only – EventKit)

Create interface:

public interface IAppleCalendarService {
  Task<bool> EnsurePermissionsAsync();
  Task<string> CreateOrUpdateEventAsync(Appointment appt);
  Task DeleteEventAsync(Appointment appt);
  Task<string> GetOrCreateClinicCalendarIdAsync(); // stores in Preferences
}


Platform code (in Platforms/iOS/AppleCalendarService.cs):

Use EventKit.EKEventStore.

On first use, request .Event access; create/find calendar named “FootTherapist”.

Map Appointment to EKEvent (set alarms from ReminderMinutesBefore).

Return event.EventIdentifier → save to ExternalEventId.

BackgroundService (iOS only)

Register BGTaskScheduler with identifier com.yourco.foottherapist.autoexport.

Schedule daily refresh on app start/resume.

Handler: call ExportService.ExportFullBackup() then reschedule.

Also add an “on-resume” timestamp check to trigger export if >24h since last run (fallback for when iOS doesn’t fire BG).

UI (pages)

PatientsPage

Search bar + list (Name, phone). Add Patient FAB.

PatientDetailPage (tabs)

Overview (core fields)

Medical (conditions/allergies/notes)

Sessions list (sum fees/unpaid)

Drawings list (open DrawingPage)

Files (generated PDFs + attachments)

GDPR actions: Export Patient, Archive

SessionEditPage

Date, Treatment, Chemicals (tokenizing entry), Fee (£), Paid toggle, Initials, Notes, Add Attachment.

CalendarPage

Week/Day view, tap to create/edit.

Toggle “Mirror to Apple Calendar”.

DrawingPage (SkiaSharp)

Foot template selector (6 presets).

Pen/eraser, color, width, undo/redo.

Save → persist strokes JSON + render PNG preview.

SettingsPage

Clinic name/address/logo (used in PDFs)

Auto-export toggle; “Run export now”

Open Exports folder; Open PDFs folder.

Seed data

On first run, insert 3 demo patients, 5 sessions, 4 chemicals, 6 appointments in current week.

Acceptance tests (manual)

Create patient → add session → generate Ledger PDF (file exists, opens).

Create appointment with 60-min reminder; enable Apple mirroring → event appears in iOS Calendar with alarm.

Draw on Plantar Left → save → appears on Patient Card PDF.

Run Export Patient → produces ZIP with JSON + PDFs + images.

Kill app, wait a day (or trigger debug) → background export creates new dated ZIP and prunes old ones.

Deliverables

Compiling MAUI app with all pages/services wired.

Platform files for iOS: AppleCalendarService.cs, BackgroundService.cs.

README with minimal build notes; code comments where platform-specific.
