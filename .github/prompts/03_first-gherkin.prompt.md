Feature: Appointment Scheduling
  
Scenario: Schedule a new appointment
    Given the user is logged into the scheduling system
    When the user requests to schedule an appointment
    Then the AI asks for the desired date and time
    Given the user enters "April 15, 2025" and "10:00 AM"
    When the user confirms
    Then the AI schedules the appointment
    Then the AI sends an email confirmation 