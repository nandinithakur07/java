import java.util.*;

class User {
    String username;
    String password;

    User(String u, String p) {
        username = u;
        password = p;
    }
}

class Question {
    String question;
    String[] options;
    int correctAnswer;

    Question(String q, String[] opt, int ans) {
        question = q;
        options = opt;
        correctAnswer = ans;
    }
}

public class OnlineExamSystem {

    static Scanner sc = new Scanner(System.in);

    static User user = new User("student", "1234");

    static ArrayList<Question> questions = new ArrayList<>();

    public static void main(String[] args) {

        loadQuestions();

        System.out.println("===== Online Examination System =====");

        if (login()) {
            int score = startExam();
            System.out.println("\nYour Score: " + score + "/" + questions.size());
        } else {
            System.out.println("Invalid Login!");
        }
    }

    static boolean login() {
        System.out.print("Enter Username: ");
        String u = sc.nextLine();
        System.out.print("Enter Password: ");
        String p = sc.nextLine();

        return u.equals(user.username) && p.equals(user.password);
    }

    static void loadQuestions() {
        questions.add(new Question(
                "Java is a ___ language?",
                new String[]{"Programming", "Markup", "Styling", "Database"},
                1
        ));

        questions.add(new Question(
                "Which keyword is used for inheritance?",
                new String[]{"this", "super", "extends", "implements"},
                3
        ));

        questions.add(new Question(
                "Which collection is dynamic?",
                new String[]{"Array", "ArrayList", "int", "String"},
                2
        ));

        questions.add(new Question(
                "JVM stands for?",
                new String[]{"Java Virtual Machine", "Java Variable Method", "Just Virtual Machine", "None"},
                1
        ));
    }

    static int startExam() {
        int score = 0;

        for (int i = 0; i < questions.size(); i++) {
            Question q = questions.get(i);

            System.out.println("\nQ" + (i + 1) + ": " + q.question);

            for (int j = 0; j < q.options.length; j++) {
                System.out.println((j + 1) + ". " + q.options[j]);
            }

            System.out.print("Enter your answer: ");
            int ans = sc.nextInt();

            if (ans == q.correctAnswer) {
                score++;
            }
        }

        return score;
    }
}
